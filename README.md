# HypnOS · Dream journal

**Flutter · Dart · Firebase · Gemini** &nbsp; | &nbsp; [Español](#español)

Capture a dream as a voice note or text, add a mood score and tags, and revisit entries in your journal. The app includes English and Spanish localization.

## Follow one entry through the code

| Step | Implementation |
| --- | --- |
| Record a voice note | [AudioService](lib/data/services/audio_service.dart) handles microphone permission, recording, pause, resume and upload. |
| Process the entry | [Gemini service](lib/data/services/gemini_service.dart) exposes audio transcription and dream analysis. |
| Store the details | [Dream](lib/data/models/dream_model.dart) represents the entry, including its date, tags, mood score, audio paths and optional transcript. |
| Revisit the journal | [DreamRepository](lib/data/repositories/dream_repository.dart) reads and writes Firestore documents and streams entries for a user. |

### Review the tests

[Dream model tests](test/models/dream_model_test.dart) cover timestamp parsing, mood scores, tags and audio paths. [Validator tests](test/validators/validators_test.dart) cover input validation. The [QA plan](QA_TEST_PLAN.md) describes additional scenarios.

The service integrations require configuration. See the [setup guide](SETUP_GUIDE.md) and [integration notes](INTEGRATION_RISKS.md) before running against a backend. Use fictional journal entries for demos.

## Español

HypnOS es un diario de sueños en Flutter. Puedes registrar un sueño en texto o audio, añadir etiquetas y anotar tu estado de ánimo. La interfaz está disponible en español e inglés.

- **Grabación** · El [servicio de audio](lib/data/services/audio_service.dart) gestiona el permiso del micrófono, las pausas y la subida de archivos.
- **Transcripción y análisis** · El [servicio de Gemini](lib/data/services/gemini_service.dart) incluye métodos para transcribir el audio y analizar el sueño.
- **Historial** · El [repositorio](lib/data/repositories/dream_repository.dart) guarda las entradas en Firestore y permite consultar los sueños de cada usuario.

Para revisar cómo se recuperan las fechas, las etiquetas y las referencias de audio, consulta las [pruebas del modelo](test/models/dream_model_test.dart). Antes de conectar los servicios, revisa la [configuración](SETUP_GUIDE.md) y las [notas de integración](INTEGRATION_RISKS.md). Usa datos ficticios en las demostraciones.
