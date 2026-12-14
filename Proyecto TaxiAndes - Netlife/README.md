# Proyecto Final Semillero Netlife 2026 — TaxiAndes

**Asistente conversacional de rutas para la cooperativa TaxiAndes**

- **Estudiante:** Héctor Alfredo Maxitana Moreira
- **Empresa asignada:** TaxiAndes (Equipo 3)

---

## Descripción

Asistente conversacional construido con **LangChain** y **Google Gemini** que:

1. Responde sobre el tarifario y el reglamento de TaxiAndes (agente Normativa – RAG).
2. Ubica lugares de recogida y destino (agente Lugares – búsqueda semántica).
3. Ordena las carreras minimizando los kilómetros en vacío (tool de Rutas).
4. Lee la agenda manuscrita de 5 carreras (agente Multimodal).
5. Registra cada carrera con su cobro (agente de Acción).
6. Coordina todo con un orquestador que tiene memoria de conversación.

---

## Cómo instalar y ejecutar

1. Clone o descargue este repositorio.
2. Abra el notebook `Proyecto_Final_TaxiAndes_Hector_Maxitana.ipynb` en VS Code o Google Colab.
3. Ejecute la celda de instalación de librerías.
4. Coloque su `GOOGLE_API_KEY` en la celda correspondiente (obtenga la clave en [Google AI Studio](https://aistudio.google.com/apikey)).
5. Ejecute todas las celdas en orden.


---

## Arquitectura

```
                     ┌─────────────────────────────┐
   Usuario (chat) ──►│        ORQUESTADOR           │  create_agent + Gemini + memoria
                     └──────────────┬──────────────┘
      ┌──────────────┬──────────────┼──────────────┬──────────────┐
      ▼              ▼              ▼              ▼              ▼
 🧠 Normativa    📍 Lugares     🗺️ Rutas       🖼️ Multimodal   ✍️ Acción
 (RAG .txt)     (RAG fichas)   (algoritmo)    (Gemini visión) (registro .txt)
```

---

## Agentes y tools

| Agente | Qué hace | Tecnología |
|---|---|---|
| Normativa | Responde sobre tarifas y reglamento, citando sección | Embeddings + Chroma (chunk por sección) |
| Lugares | Convierte nombres de lugares en coordenadas | Embeddings + Chroma (chunk por ficha, coordenadas en metadata) |
| Rutas | Ordena carreras minimizando km en vacío y calcula cobros | `@tool` + fuerza bruta + vecino más cercano |
| Multimodal | Lee la agenda manuscrita | Gemini visión |
| Acción | Registra carreras validando datos obligatorios | `@tool` + archivo .txt |
| Orquestador | Decide qué tool usar y mantiene memoria | `create_agent` + `InMemorySaver` |

---

## Algoritmo de rutas

- **Problema:** ordenar 5 carreras minimizando los kilómetros en vacío.
- **Solución exacta:** fuerza bruta (5! = 120 permutaciones).
- **Heurística de comparación:** vecino más cercano.
- Se reporta el ahorro de km del orden óptimo frente al orden de la agenda.
- Distancia usada en la demo: haversine (el grafo OpenStreetMap queda disponible para una versión con Dijkstra real).

---

## Decisiones técnicas

| Decisión | Valor | Justificación |
|---|---|---|
| Modelo LLM | gemini-2.0-flash | Multimodal, temperature=0 |
| Embeddings | text-embedding-004 | Compatible con Chroma y coseno |
| Chunking normativa | Por sección numerada | Facilita la cita de sección |
| Chunking lugares | Un chunk por ficha | Coordenadas en metadata |
| top_k | 3 | Balance contexto / ruido |
| Memoria | InMemorySaver + thread_id | Conversación multi-turno |

---

## Limitaciones conocidas

- La distancia haversine no sigue las calles reales.
- El orden no verifica de forma estricta todas las horas de llegada obligatorias.
- El grafo `.graphml` es opcional en esta versión por su tamaño.

---

## Estructura del repositorio

```
├── README.md
├── Proyecto_Final_TaxiAndes_Hector_Maxitana.ipynb
├── Enunciado_TaxiAndes.md
├── base_conocimiento/
│   ├── 01_Ordenanza_Tarifaria_TaxiAndes.txt
│   └── 02_Reglamento_Operacion_Conductores.txt
├── datos_mapa/
│   ├── fichas_estacionamientos_taxis.txt
│   └── fichas_lugares_referencia.txt
└── imagenes/
    └── agenda_carreras.png
```

---

## Video

https://1drv.ms/f/c/40ec2e26e1cdb2ee/IgAOHxDsHa0fTYzi1fuVRu86AcearPpuG-wv78dsAzdmkHE?e=fLROgX