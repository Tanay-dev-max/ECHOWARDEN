# EchoWarden

A real-time prototype that classifies forest sounds and alerts rangers to possible poaching.
Built as a team project for a Design Patterns course.

**Team:** Venkatapuram Tanay, Rangesh, Varun

## What it does
- Five simulated sensors across four zones send in sound features.
- Each sound is labelled as a gunshot, engine, heavy vehicle, animal or background noise.
- Confirmed threats alert the rangers, the dashboard, a simulated drone and an incident log.
- A ranger can dismiss a false alarm, and undo it.
- If the cloud model is offline, it switches to a backup model.

## Run it
```bash
npm install
npm test     # 16 tests
npm start    # http://localhost:3000
```

## Design patterns used
| Pattern | File |
|---|---|
| Builder, Prototype | `src/domain/creational.js` |
| Composite, Flyweight, Decorator | `src/domain/structural.js` |
| Observer, Memento | `src/domain/behavioral.js` |
| Adapter | `src/ai/providers.js` |
| Strategy | `src/ai/tasks.js` |
| Facade | `src/ai/AIService.js`, `src/services/DetectionFacade.js` |

## Limitations
- The sensors, audio, AI models and drone are all simulated. No hardware was used.
- Parts of the code were written with AI coding tools.
