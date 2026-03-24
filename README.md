# 🤖 portfolio-automatyzacje

Kolekcja automatyzacji zbudowanych w **n8n** — narzędziu do orkiestracji przepływów danych i integracji AI. Każda automatyzacja rozwiązuje realny problem biznesowy i może być łatwo zaimportowana oraz dostosowana do własnych potrzeb.

---

## 📁 Struktura repozytorium

```
portfolio-automatyzacje/
├── ai-integracje/
│   ├── Damian agent.json
│   └── Damian wikipedia.json
├── email-powiadomienia/
│   └── Asystent Inwestycyjny.json
├── pobieranie-danych/
│   └── Asystent Inwestycyjny.json
├── screenshots/
│   └── ...
└── README.md
```

---

## 🔧 Automatyzacje

### 1. Integracje z AI (OpenAI / Gemini)
Przepływy łączące zewnętrzne źródła danych z modelami językowymi (LLM) w celu automatycznej analizy i generowania treści.

**Przykładowe zastosowania:**
- Automatyczna analiza danych finansowych przez Gemini API
- Generowanie raportów i podsumowań na podstawie pobranych danych
- Inteligentne przetwarzanie informacji z zewnętrznych API

**Technologie:** n8n, Google Gemini, OpenAI API, HTTP Request

---

### 2. Automatyzacje email / powiadomienia
Przepływy automatycznie wysyłające powiadomienia i odpowiedzi na podstawie zdefiniowanych wyzwalaczy.

**Przykładowe zastosowania:**
- Wysyłanie cyklicznych raportów na email
- Powiadomienia o zdarzeniach z zewnętrznych systemów
- Automatyczne odpowiedzi i przekierowania wiadomości

**Technologie:** n8n, Gmail, SMTP, 

---

### 3. Pobieranie danych z API
Przepływy pobierające i przetwarzające dane z zewnętrznych źródeł w celu dalszej analizy lub przesyłania dalej.

**Przykładowe zastosowania:**
- Automatyczne pobieranie danych finansowych (giełda, wskaźniki)
- Agregacja danych z wielu źródeł do jednego raportu
- Transformacja i czyszczenie danych przed przetwarzaniem przez AI

**Technologie:** n8n, HTTP Request, JSON, REST API

---

## 🚀 Jak zaimportować automatyzację do n8n?

1. Zainstaluj n8n lokalnie lub użyj n8n Cloud:
   ```bash
   npm install n8n -g
   n8n start
   ```
2. Otwórz interfejs n8n w przeglądarce (`http://localhost:5678`)
3. Kliknij **"New Workflow"** → menu (⋯) → **"Import from file"**
4. Wybierz plik `.json` z tego repozytorium
5. Uzupełnij własne klucze API w węzłach (Credentials)
6. Kliknij **"Execute Workflow"** lub ustaw harmonogram

> ⚠️ **Ważne:** Pliki JSON nie zawierają żadnych kluczy API ani haseł. Przed uruchomieniem należy skonfigurować własne credentials w ustawieniach n8n.

---

## 🛠️ Wymagania

| Narzędzie | Wersja |
|---|---|
| n8n | 1.0+ |
| Node.js | 18+ |
| Klucz Google AI Studio | https://aistudio.google.com |
| Klucz API OpenAI | platform.openai.com |

---

## 📌 Czego się nauczyłem budując te automatyzacje

- Projektowania wieloetapowych przepływów danych z logiką warunkową
- Integracji modeli językowych (LLM) z zewnętrznymi źródłami danych
- Obsługi REST API i transformacji danych JSON w n8n
- Automatyzacji powtarzalnych procesów biznesowych bez pisania kodu

---

## 🔮 Plany rozwoju

- [ ] Agent finansowy w czystym Pythonie (LangChain + Claude API)
- [ ] Automatyczne raporty inwestycyjne generowane codziennie rano
- [ ] Integracja z bazą danych do przechowywania historii analiz
- [ ] Agent tradingowy na koncie paper trading (Alpaca Markets)



