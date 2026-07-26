# TICKET-001: "Enigo state not initialized" vid inklistring på KDE Wayland

**Status:** Öppen / Ej påbörjad
**Prioritet:** Hög
**Plats:** `/mnt/btc_ssd/codespace-2026/Handy-build`
**Byggd version:** `Handy_0.9.4_amd64.deb` (PR #1756 branch)
**Miljö:** Kubuntu, KDE Plasma, Wayland, Radeon AI PRO R9700, ROCm 7.2.2

---

## Symptom
När man kör Handy och försöker klistra in transkriberad text:
`Failed to paste transcription: Enigo state not initialized`

## Diagnos (från kodläsning, ingen ändring gjord)
Felet kommer från `src-tauri/src/clipboard.rs:21`:

    let enigo_state = app_handle.try_state::<EnigoState>()
        .ok_or("Enigo state not initialized")?;

Det betyder att `EnigoState` aldrig registrerades i Tauris managed state.

Kedjan:
1. Frontend anropar `initializeEnigo()` ENDAST när `onboardingStep === "done"`
   (`src/App.tsx:61`). På Linux finns inget accessibility-steg, så det ska nås.
2. `initialize_enigo` (`src-tauri/src/commands/mod.rs:134`) kör `EnigoState::new()`
   som i sin tur kör `Enigo::new(&Settings::default())` (`src-tauri/src/input.rs:11`).
3. Om `Enigo::new()` misslyckas på Wayland returneras ett fel och `app.manage(...)`
   (`mod.rs:146`) körs ALDRIG → state saknas → felet vid inklistring.

Enigo är byggd med `features = ["wayland"]` (`src-tauri/Cargo.toml:59`), så
Wayland-backenden är med i binären.

**Slutsats:** Det är inte en filbehörighet i klassisk mening. Antingen:
- (A) `Enigo::new()` lyckas inte initiera input-backend på KDE Wayland (X11/Wayland
  display-issue), ELLER
- (B) den "native tool"-vägen på Linux (wtype/ydotool) som testas FÖRST i
  `try_send_key_combo_linux` (`clipboard.rs`) misslyckas och fallback:en till Enigo
  också failar.

## Vad som behövs göras (förslag, i ordning)

### Steg 1 — Fånga det verkliga felet (ingen kodändring)
Kör Handy från terminal med debug-logg och klistra in vad som kommer:

    RUST_LOG=debug handy 2>&1 | grep -i enigo

Möjliga utfall:
- `Failed to initialize Enigo: ...` → Enigo::new() failar (spår A)
- `Using wl-copy for clipboard write` men ingen paste → native-tool-vägen (spår B)
- `Enigo already initialized` saknas men felet kommer ändå → state registreras ej

### Steg 2 — Verifiera runtime-verktyg på Wayland
Handy behöver ett virtuellt tangentbordsverktyg för inklistring på Wayland.
Kontrollera att `wtype` är installerat:

    which wtype || echo "WType SAKNAS"

Om saknas (sudo, användaren kör):

    sudo apt install -y wtype

### Steg 3 — Läs `try_send_key_combo_linux` i clipboard.rs
Bekräfta exakt vilket verktyg den föredrar (wtype/ydotool/xdotool) och under vilka
villkor den faller tillbaka på Enigo. Detta avgör om fixen är "installera wtype"
eller "Enigo initierar inte på Wayland".

### Steg 4 — Beslut om fix (kräver användargodkännande innan kodändring)
Två huvudspår:
- **Spår B (vanligast på Wayland):** se till att wtype finns + att Handy använder
  det för paste istället för Enigo. Ingen/minimal kodändring.
- **Spår A:** Enigo::new() failar på Wayland → behövs förmodligen korrekt
  Wayland/display-setup eller en patch i `input.rs` för att initiera Enigo mot
  rätt backend. Större kodändring.

## Blockers / öppna frågor
- Är `wtype` installerat? (okänt — steg 2)
- Vad exakt säger `RUST_LOG=debug handy`? (okänt — steg 1)
- Fungerar paste i andra appar via wtype? (`wtype "test"` i en textruta)

## Relaterat
- PR #1756 (källan till den byggda branchen) omskrev `clipboard.rs` + slog på
  Enigos Wayland-backend.
- Installed deb: `bundle/deb/Handy_0.9.4_amd64.deb`
- Avinstallera vid behov: `sudo dpkg -r handy` (kontrollera exakt namn med
  `dpkg -l | grep -i handy`)
