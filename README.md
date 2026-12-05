# HFOKY APP

<p align="center">
  <img src="https://img.shields.io/badge/Android-13%2B-green.svg?style=for-the-badge&logo=android" alt="Android" />
  <img src="https://img.shields.io/badge/Kotlin-2.2-blue.svg?style=for-the-badge&logo=kotlin" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-purple.svg?style=for-the-badge&logo=jetpackcompose" alt="Compose" />
  <img src="https://img.shields.io/badge/Architecture-MVVM-orange.svg?style=for-the-badge" alt="MVVM" />

---

## O APLIKACJI

Hfoky app to nowoczesna i intuicyjna aplikacja mobilna stworzona dla handlarzy i pasjonatów flipowania telefonów. Pozwala śledzić zakupy, koszty naprawy, wysyłki, zyski netto oraz generować interaktywne listy usterek i testy sprawności urządzeń.

---

## GŁÓWNE FUNKCJE

### 1. Śledzenie Finansów i Flipów
* **Baza danych SQLite (Room)**: Pamięć urządzeń, stan baterii, koszty zakupu, wysyłki i napraw.
* **Kalkulator Zysku Netto**: Wyliczanie faktycznego zarobku i zamrożonego kapitału w czasie rzeczywistym.
* **Statusy Flipów**: W trakcie handlu, Sprzedany, Odwołany przez sprzedającego / kupującego.
* **Dodawanie fotografii urządzenia do bazy danych (v1.3+)

### 2. Interaktywny Test Sprawności (Checklist)
* Dedykowane okno dialogowe z checklistą podzespołów (Ekran, Dotyk, Bateria, Aparat, Ładowanie, FaceID / Fingerprint, Wi-Fi, Zasięg, Głośniki, Mikrofon, Obudowa, Przyciski).
* Błyskawiczny podgląd uszkodzeń w postaci chipów ostrzegawczych na karcie telefonu.

### 3. Wielojęzyczność (Multi-language)
* Pełna obsługa języka Polskiego oraz Angielskiego z natychmiastowym przełączaniem w czasie rzeczywistym.

### 4. Kopia Zapasowa i Automatyczne Aktualizacje OTA
* **Eksport i Import Bazy**: Wysyłanie pełnej bazy danych SQLite jednym kliknięciem przez WhatsApp, Messenger lub Dysk Google.
* **Wbudowane Aktualizacje z GitHuba**: Aplikacja automatycznie sprawdza nowe wydania `.apk` w repozytorium GitHub (`bodek5/app-update`), umożliwiając pobranie i instalację 1-kliknięciem.

---

## WYMAGANIA
Aplikacja działa na Android 9+, jednak nie ładuje się w niej poprawnie liquid Glass wprowadzony w wersji v1.3, przez co zaleca się korzystać z androida 13+ bądź z starszej wersji aplikacji bez nowych efektów i funkcji.

---

## INSTALACJA

1. Pobierz najnowszy plik **app-release.apk** z zakładki [Releases](https://github.com/bodek5/app-update/releases/latest).
2. Otwórz pobrany plik na swoim telefonie Android.
3. Zezwól na instalację z nieznanych źródeł i zainstaluj aplikację.

---

## AUTOR

Stworzone przez **hfoky**  
Developed with assistance from **Google Gemini AI Agent** and **Github copilot**  
*hfoky app &copy; 2026. All rights reserved.*
