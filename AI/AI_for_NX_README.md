# AI-demonstrasjon for Video Management System (VMS)

Dette prosjektet er en enkel demonstrasjon på hvordan man kan bruke kunstig intelligens (AI) til å analysere videoinnhold fra et VMS som **Network Optix (Nx Witness)**.

Scriptet bruker en populær AI-modell kalt **YOLOv8** for å gjenkjenne objekter (som mennesker, biler, etc.) i en videofil og tegner bokser rundt dem. Dette er et perfekt utgangspunkt for å vise potensialet i smarte videoanalyser.

![Eksempel på objektgjenkjenning](https://ultralytics.com/images/val_batch0_pred.jpg)
*(Bildekilde: Ultralytics YOLOv8)*

---

## Hvordan det fungerer

1.  **Videobehandling**: Scriptet bruker `OpenCV`, et kraftig bibliotek for datamaskinsyn, til å lese en videofil bilde for bilde.
2.  **AI-analyse**: Hvert bilde sendes til en ferdigtrent **YOLOv8-modell** (levert via `ultralytics`-biblioteket). Modellen returnerer en liste over objekter den har funnet, samt deres posisjon i bildet.
3.  **Visualisering**: Scriptet tegner rektangler og merkelapper rundt de gjenkjente objektene på hvert bilde før det vises på skjermen.

## Forutsetninger og Installasjon

For å kjøre dette scriptet trenger du Python installert på maskinen din.

1.  **Installer Python**: Last ned og installer Python fra python.org.

2.  **Installer biblioteker**: Åpne en terminal (CMD, PowerShell, eller Terminal) og installer de nødvendige Python-bibliotekene med følgende kommando:

    ```bash
    pip install opencv-python ultralytics
    ```

## Python-scriptet

Lag en fil med navnet `demonstrer_ai.py` og lim inn koden nedenfor.

```python
import cv2
from ultralytics import YOLO

# --- Konfigurasjon ---
# Last inn en ferdigtrent YOLOv8-modell.
# 'yolov8n.pt' er en liten og rask modell, perfekt for demonstrasjoner.
# Biblioteket laster ned modellen automatisk første gang du kjører scriptet.
model = YOLO('yolov8n.pt')

# Angi stien til videofilen du vil analysere.
# ENDRE DENNE: Bytt ut "din_video.mp4" med stien til din videofil.
# For eksempel: "C:/Users/DittNavn/Videos/nx_export.mp4"
video_path = "din_video.mp4"

# --- Videobehandling ---
# Åpne videofilen
cap = cv2.VideoCapture(video_path)

# Sjekk om videofilen ble åpnet korrekt
if not cap.isOpened():
    print(f"Feil: Kunne ikke åpne videofilen: {video_path}")
    exit()

# Loop gjennom hver ramme i videoen
while cap.isOpened():
    # Les en ramme fra videoen
    success, frame = cap.read()

    if success:
        # Kjør YOLOv8-inferens på rammen
        # 'conf=0.5' betyr at vi bare vil se objekter modellen er minst 50% sikker på.
        results = model(frame, conf=0.5)

        # Visualiser resultatene på rammen
        # Dette tegner boksene og merkelappene for oss.
        annotated_frame = results[0].plot()

        # Vis den annoterte rammen i et vindu
        cv2.imshow("AI Demonstrasjon for Network Optix", annotated_frame)

        # Avslutt loopen hvis 'q'-tasten trykkes
        if cv2.waitKey(1) & 0xFF == ord("q"):
            break
    else:
        # Avslutt loopen hvis vi har nådd slutten av videoen
        break

# Frigjør ressursene
cap.release()
cv2.destroyAllWindows()

print("Videoanalyse fullført.")
```

## Slik kjører du demonstrasjonen

1.  **Eksporter en video**: Gå inn i din Network Optix-klient, finn en relevant hendelse, og eksporter et kort videoklipp som en `.mp4`-fil.

2.  **Plasser videofilen**: Legg den eksporterte videofilen i samme mappe som `demonstrer_ai.py`-scriptet.

3.  **Oppdater scriptet**: Åpne `demonstrer_ai.py` og endre verdien til `video_path` til navnet på din videofil.
    ```python
    # Eksempel
    video_path = "mitt_nx_klipp.mp4"
    ```

4.  **Kjør scriptet**: Naviger til mappen i terminalen din og kjør kommandoen:
    ```bash
    python demonstrer_ai.py
    ```

Et vindu vil nå åpnes og spille av videoen din med AI-genererte bokser rundt gjenkjente objekter. Trykk på `q`-tasten for å avslutte.

---

## Neste steg: Ekte integrasjon

Denne demonstrasjonen er et utgangspunkt. En fullverdig integrasjon med Network Optix ville involvert:

*   **Sanntidsstrømming**: Hente video direkte fra kameraer via RTSP-strømmer i stedet for å bruke en fil.
*   **Metadata SDK**: Bruke Network Optix sin Metadata SDK til å sende objektdata (posisjon, klasse, sikkerhet) tilbake til VMS-serveren.
*   **Resultat i Nx Witness**: Dette gjør at boksene og merkelappene vises *direkte* i Nx Witness-klienten. I tillegg blir alle gjenkjente objekter lagret som søkbare hendelser, slik at du kan søke etter "person" eller "bil" i arkivet.