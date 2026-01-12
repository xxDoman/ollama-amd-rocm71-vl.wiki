
Temat: [PORADNIK] Ollama 0.13.5 + ROCm 7.1 na AMD Radeon Instinct MI50 (32GB) – Działa! (Docker & Host)

Cześć wszystkim,

Chciałbym podzielić się wynikami mojej walki z uruchomieniem najnowszej wersji Ollama (0.13.5) na karcie AMD Radeon Instinct MI50 (32GB) przy użyciu najnowszych sterowników ROCm 7.1.

Dlaczego to takie ważne? Starsze wersje (np. 0.12.3) działały stabilnie, ale brakowało w nich obsługi nowych modeli Vision-Language (VL). Z kolei nowsze wersje (0.13.x) na standardowych binarkach crashowały "runnera" przy próbie wykrycia GPU na tej karcie.

Specyfikacja Testowa:

* Karta: AMD Radeon Instinct MI50 32GB (gfx906)
* System: Ubuntu 24.04.3 LTS (Kernel 6.14.0)
* Sterowniki: ROCm 7.1.0
* Ollama: 0.13.5 (z pełnym wsparciem Vision)

Walka (co NIE działało):

* Ollama wykrywała GPU, ale proces ollama-runner wywalał się (segmentation fault / runner crashed) w momencie inicjalizacji backendu HIP.
* Próby "przeszczepienia" bibliotek ze starej wersji do nowej kończyły się fiaskiem (niezgodność ABI).

Rozwiązanie: Kompilacja na hoście
Kluczem do sukcesu okazało się skompilowanie Ollamy wraz z bibliotekami bezpośrednio pod architekturę MI50 na hoście, a następnie spakowanie tego do kontenera.

1. Instalacja na hoście: Użyłem sterowników AMDGPU 7.1 (usecase=rocm,hip) na Ubuntu 24.04.
2. Kompilacja i Tensory: Zbudowanie Ollamy ze źródeł z linkowaniem do systemowych bibliotek ROCm 7.1 oraz ręczne dorzucenie bibliotek tensorowych (rocBLAS) pod architekturę Mi50 do archiwum.
3. Zmienne środowiskowe: Wymuszenie obsługi karty MI50 (gfx906) przez HSA_OVERRIDE_GFX_VERSION=9.0.6.

Gotowy Obraz Docker
Abyście nie musieli przechodzić przez proces kompilacji, przygotowałem gotowy obraz.

Link do Docker Hub: xxdoman/ollama-amd-rocm71-vl

---

JAK URUCHOMIĆ (2 metody)

Opcja 1: Samodzielna Ollama (Terminal / API)
Jeśli potrzebujesz tylko backendu do działania w terminalu, użyj tego polecenia:

```bash
docker run -d \
  --device /dev/kfd \
  --device /dev/dri \
  -e HSA_OVERRIDE_GFX_VERSION=9.0.6 \
  -p 11434:11434 \
  --name ollama-mi50 \
  xxdoman/ollama-amd-rocm71-vl:latest

```

Opcja 2: Zestaw z Open WebUI
Jeśli chcesz mieć ładny interfejs graficzny (jak ChatGPT), najlepiej spiąć Ollamę i Open WebUI w jednej sieci Dockera. Zmień tylko IP na localhost (127.0.0.1), jeśli testujesz lokalnie.

1. Utwórz dedykowaną sieć Dockera:

```bash
docker network create ollama-net
# Sprawdzenie:
docker network ls

```

2. Zatrzymaj stare kontenery (jeśli masz):

```bash
docker stop ollama-mi50 open-webui
docker rm ollama-mi50 open-webui

```

3. Uruchom Ollamę w tej sieci:
Uwaga: nazwa kontenera (--name ollama) jest tu kluczowa, bo służy jako hostname.

```bash
docker run -d \
  --name ollama \
  --network ollama-net \
  --device /dev/kfd \
  --device /dev/dri \
  -e HSA_OVERRIDE_GFX_VERSION=9.0.6 \
  -v ollama_models:/root/.ollama \
  -p 11434:11434 \
  xxdoman/ollama-amd-rocm71-vl:latest

```

4. Uruchom Open WebUI w tej samej sieci:

```bash
docker run -d \
  --name open-webui \
  --network ollama-net \
  -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://ollama:11434 \
  ghcr.io/open-webui/open-webui:latest

```

Klucz: http://ollama:11434 działa, bo kontenery są w tej samej sieci ollama-net.

5. Wejdź w przeglądarce:
Kliknij: http://localhost:3000
Open WebUI samo zobaczy Ollamę, bez wpisywania IP hosta.
6. Szybki test z hosta (opcjonalnie):

```bash
curl http://localhost:11434/api/tags

```

---


Testy:

1. Przy ograniczeniu do 160W

Model :qwen3-vl:8b


```bash 
sudo rocm-smi --setpoweroverdrive 160
```
```bash
========================= ROCm System Management Interface =========================
============================= Set GPU Power OverDrive ==============================
GPU[0]          : Successfully set power to: 160W
====================================================================================
=============================== End of ROCm SMI Log ================================
```

```bash
for i in 1 2; do
  curl -s http://127.0.0.1:11434/api/generate \
    -H 'Content-Type: application/json' \
    -d '{
      "model":"qwen3-vl:8b",
      "prompt":"Napisz długi tekst po polsku.",
      "stream":false,
      "keep_alive":"10m",
      "options":{
        "num_predict":512,
        "temperature":0.7
      }
    }' \
  | jq '{
      prompt_eval_count,
      prompt_eval_duration,
      prompt_tok_s: (if (.prompt_eval_duration>0) then (.prompt_eval_count / (.prompt_eval_duration/1000000000.0)) else null end),
      eval_count,
      eval_duration,
      gen_tok_s: (if (.eval_duration>0) then (.eval_count / (.eval_duration/1000000000.0)) else null end),
      total_duration,
      load_duration
    }'
done
```
Odpowiedź:
```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 90103251,
  "prompt_tok_s": 210.86919494170084,
  "eval_count": 512,
  "eval_duration": 8245973268,
  "gen_tok_s": 62.09091193478751,
  "total_duration": 11479758894,
  "load_duration": 2979098769
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 16327358,
  "prompt_tok_s": 1163.6910270479768,
  "eval_count": 512,
  "eval_duration": 8262148061,
  "gen_tok_s": 61.969356663650814,
  "total_duration": 8480675842,
  "load_duration": 75909349
}
```
przy ustawieniach domyślnych

```bash
 sudo rocm-smi --resetpoweroverdrive
```
```bash
========================= ROCm System Management Interface =========================
============================ Reset GPU Power OverDrive =============================
GPU[0]          : Successfully reset Power OverDrive to: 225W
====================================================================================
=============================== End of ROCm SMI Log ================================
```
```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 89801185,
  "prompt_tok_s": 211.57849977146736,
  "eval_count": 512,
  "eval_duration": 7528056960,
  "gen_tok_s": 68.0122377820053,
  "total_duration": 9974751427,
  "load_duration": 2203166919
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 16256884,
  "prompt_tok_s": 1168.7356568454325,
  "eval_count": 512,
  "eval_duration": 7545702814,
  "gen_tok_s": 67.85318910917819,
  "total_duration": 7766400519,
  "load_duration": 75704025
}
```

2.
1. Przy ograniczeniu do 160W

Model :qwen3-vl:32b
```bash

for i in 1 2; do
  curl -s http://127.0.0.1:11434/api/generate \
    -H 'Content-Type: application/json' \
    -d '{
      "model":"qwen3-vl:32b",
      "prompt":"Napisz długi tekst po polsku.",
      "stream":false,
      "keep_alive":"10m",
      "options":{
        "num_predict":512,
        "temperature":0.7
      }
    }' \
  | jq '{
      prompt_eval_count,
      prompt_eval_duration,
      prompt_tok_s: (if (.prompt_eval_duration>0) then (.prompt_eval_count / (.prompt_eval_duration/1000000000.0)) else null end),
      eval_count,
      eval_duration,
      gen_tok_s: (if (.eval_duration>0) then (.eval_count / (.eval_duration/1000000000.0)) else null end),
      total_duration,
      load_duration
    }'
done
```
```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 283588131,
  "prompt_tok_s": 66.99857265888183,
  "eval_count": 512,
  "eval_duration": 29597223811,
  "gen_tok_s": 17.298919765904255,
  "total_duration": 35085680263,
  "load_duration": 5039494950
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 56549141,
  "prompt_tok_s": 335.990956962547,
  "eval_count": 512,
  "eval_duration": 29777912527,
  "gen_tok_s": 17.193952045354532,
  "total_duration": 30047146664,
  "load_duration": 76345965
}
```
Pzy 225W (default)
```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 51184593,
  "prompt_tok_s": 371.2054523907223,
  "eval_count": 512,
  "eval_duration": 26354778379,
  "gen_tok_s": 19.427217054800643,
  "total_duration": 26614239095,
  "load_duration": 74661972
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 51885821,
  "prompt_tok_s": 366.1886741659152,
  "eval_count": 512,
  "eval_duration": 26412711206,
  "gen_tok_s": 19.384605995453143,
  "total_duration": 26667718560,
  "load_duration": 69373248
}
```

### 📊 Porównanie wydajności (Generation Speed)


```markdown
 📈 Podsumowanie wydajności (tok/s)

**Qwen3-VL 8B**
* 160W: ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 62.1

* 225W: ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 68.0 (+9.5%)

**Qwen3-VL 32B**
* 160W: ▓▓▓▓▓▓ 17.3

* 225W: ▓▓▓▓▓▓▓ 19.4 (+12.1%)

> **Wnioski z testów:**
> Karta MI50 wykazuje świetną efektywność energetyczną przy 160W. 
> Obniżenie limitu mocy o **30%** (z 225W na 160W) skutkuje spadkiem wydajności o zaledwie **~10%**, 
> co znacząco poprawia kulturę pracy (temperatury) przy minimalnej stracie szybkości.

```


Ważne uwagi:

* Wymagane jest przekazanie urządzeń /dev/kfd i /dev/dri.
* Zmienna HSA_OVERRIDE_GFX_VERSION=9.0.6 jest niezbędna – bez niej runner nie wystartuje poprawnie.
* Jeśli macie problemy z pamięcią lub runner crashed przy ładowaniu modeli, warto sprawdzić HSA_ENABLE_SDMA=0 (u mnie działa bez tego, ale na niektórych konfiguracjach pomaga).

Powodzenia w testowaniu modeli VL na "emerytowanych" MI50! Dajcie znać, jak Wam śmiga.