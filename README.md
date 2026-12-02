# ACMA-Chess: Arquitectura Cognitiva Multi-Agente para el Razonamiento en Ajedrez

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lalols12/ACMA-Chess/blob/main/notebooks/ACMA_Chess.ipynb)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Neural%20Policy-ee4c2c.svg)](https://pytorch.org/)
[![python-chess](https://img.shields.io/badge/python--chess-UCI%20%26%20Polyglot-green.svg)](https://python-chess.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**ACMA-Chess** (*Arquitectura Cognitiva Multi-Agente para Ajedrez*) es un motor neuro-simbólico y tutor cognitivo experimental que modela el razonamiento ajedrecístico mediante un **"Consejo Cognitivo"** de cinco agentes especializados coordinados a través de una arquitectura de pizarra (*Shared Message Pool*).

Inspirado en la **Teoría Dual del Pensamiento** (Kahneman), los **subestados e impasses de la arquitectura cognitiva Soar** y los paradigmas de **debate adversarial en Sistemas Multi-Agente (LLM-MA)**, el sistema combina intuición rápida amortizada, libros maestros Polyglot indexados por Zobrist Hash, búsqueda profunda Alfa-Beta con *Quiescence Search* y un módulo de **Explicabilidad (XAI)** en tiempo real respaldado por Stockfish.

---

## Arquitectura del Consejo Cognitivo

A diferencia de los motores monolíticos de fuerza bruta o los LLMs puros propensos a alucinaciones espaciales, ACMA-Chess desacopla la percepción determinista, la memoria, la intuición y el cálculo deliberado:

![Diagrama de Arquitectura ACMA-Chess](assets/arquitectura.jpg)

### Perfilado de Agentes y Bus Central

| Componente | Rol Cognitivo | Implementación Técnica | Función Principal |
| :--- | :--- | :--- | :--- |
| **Shared Message Pool** | Memoria de Trabajo (*Blackboard*) | `SharedMessagePool` | Bus centralizado de estado (FEN, jugadas legales, $Q$-values, banderas de *impasse*, variantes y veredictos). |
| **1. Perceptor** | Percepción Sensorial y Reglas | `PerceptorAgent` (`python-chess`) | Extrae el estado FEN y filtra el espacio de acción a movimientos 100% legales, erradicando alucinaciones. |
| **2. Intuitivo** | Sistema 1 (Planificación Amortizada) | `IntuitiveAgent` (Stockfish `depth=1` + PST + PyTorch) | Evalúa candidatos en milisegundos sin construir árboles profundos, asignando $Q$-values y confianza. |
| **3. Calculador** | Sistema 2 (Subestados Soar) | `CalculatorAgent` (Negamax Alfa-Beta + *Quiescence*) | Se activa exclusivamente ante un *Impasse* (empate cercano, jaque o táctica aguda) para profundizar líneas. |
| **4. Crítico** | Autocrítica y Debate Adversarial | `CriticAgent` | Simula réplicas del oponente y veta variantes que permitan mate inmediato o pérdidas graves ($\ge 3.2$ pts). |
| **5. Archivista** | Memoria Semántica y Episódica | `ArchivistAgent` (`chess.polyglot` + *Chunking*) | Consulta libros binarios `.bin` por Zobrist Hash con selección ponderada y guarda reglas aprendidas tras *impasses*. |
| **Módulo XAI** | Explicabilidad Pedagógica | `ExplainabilityModule` (Stockfish + Telemetría) | Traduce evaluaciones en centipeones, líneas PV, pérdida de centipeones (CPL) y vetos en lenguaje natural. |

---

## Ciclo Operativo por Turno

1. **Percepción:** El *Perceptor* actualiza el FEN y las jugadas legales en el `SharedMessagePool`.
2. **Priming Teórico:** El *Archivista* consulta el hash de Zobrist en el libro Polyglot (`.bin`) o recupera una regla episódica previa (*chunking*). Si hay coincidencia teórica, ejecuta de inmediato.
3. **Evaluación Intuitiva (Sistema 1):** El *Intuitivo* califica todas las jugadas legales mediante su oráculo amortizado.
4. **Detección de Impasse:** El *Calculador* verifica si existe ambigüedad ($\Delta Q < 0.40$), amenaza de jaque o banderas tácticas. Si la posición es clara y segura, se ejecuta la jugada intuitiva.
5. **Resolución Deliberada y Debate (Sistema 2):** Ante un *Impasse*, el *Calculador* ejecuta poda Alfa-Beta con búsqueda de calma (*Quiescence Search*) y el *Crítico* audita las variantes para vetar errores graves.
6. **Consolidación (*Chunking*):** Si el cálculo deliberado corrige la intuición inicial, el *Archivista* almacena la nueva regla episódica para futuras partidas.

---

## Inicio Rápido (Google Colab)

El proyecto está empaquetado como un cuaderno auto-contenido para ejecutarse sin configuración local:

1. Haz clic en el botón **"Open in Colab"** al inicio de este documento (o abre `notebooks/ACMA_Chess.ipynb`).
2. Ejecuta la **Celda 1** para instalar automáticamente `stockfish`, `python-chess`, `torch` y descargar el libro maestro Polyglot (si no hay conexión externa, el *Archivista* compila automáticamente un libro `.bin` base con aperturas abiertas, semiabiertas, cerradas e indias).
3. Ejecuta las celdas secuencialmente hasta llegar a la **Suite de Pruebas Unitarias** y al **Bucle de Juego Interactivo con XAI**.

### Ejecución Local (Opcional)

```bash
git clone https://github.com/Lalols12/ACMA-Chess.git
cd ACMA-Chess
pip install -r requirements.txt
# Asegúrate de tener el binario de Stockfish instalado en tu sistema (ej. sudo apt install stockfish)
jupyter notebook notebooks/ACMA_Chess.ipynb
```

---

## Validación Experimental y Telemetría XAI

El sistema cuenta con una suite automatizada (`TestACMAChessV3` mediante `unittest`) que verifica en **~0.15s**:
* Extracción determinista de movimientos legales sin alucinaciones (`test_01`).
* Consulta por Zobrist Hash en libros Polyglot para defensas teóricas como la Siciliana (`test_02`).
* Penalización posicional de piezas desconectadas en bordes frente al control central (`test_03`).
* Resolución exacta de mates forzados mediante búsqueda Alfa-Beta (`test_04`).
* Veto adversarial del *Crítico* ante celadas de mate inmediato del oponente (`test_05`).
* Generación de explicaciones estructuradas de pérdida de centipeones (CPL) y variantes principales (`test_06`).

### Ejemplo de Salida del Módulo de Explicabilidad (XAI)

```text
[Análisis XAI Jugador]: Imprecisión leve (moviendo alfil) (pérdida de 0.85 peones; Stockfish prefería [g1f3]). Balance tras tu jugada: -0.42 peones (perspectiva Blancas).

El Consejo Cognitivo está pensando...
ACMA-Chess respondió: c7b6

[Explicación IA - Sistema 2 (Soar + Crítico)]: Elegí [c7b6] tras detectar un Impasse (Conflicto de empate (diff: 0.140 < 0.4)). El Calculador exploró 312 nodos con poda Alfa-Beta. Valoración resultante: -0.45 peones (perspectiva Blancas) | Línea esperada (PV): c7b6 → b1c3 → g8f6 → f1e2.
```

---

## Estructura del Repositorio

```text
ACMA-Chess/
├── notebooks/
│   └── ACMA_Chess.ipynb   # Implementación completa del motor, pruebas unitarias y juego interactivo
├── docs/
│   ├── documento_tecnico.pdf   # Documento formal de arquitectura y fundamentos cognitivos
├── assets/
│   └── arquitectura.jpeg           # Diagrama de flujo del Consejo Cognitivo
├── requirements.txt                    # Dependencias principales (python-chess, torch)
└── README.md
```

---

## Trabajo Futuro

* **Políticas Neuronales Preentrenadas:** Sustituir el oráculo superficial del *Intuitivo* por modelos Transformer entrenados sobre partidas de grandes maestros (ej. *ChessBench*).
* **Tutoría Socrática Generativa:** Integrar un LLM ligero (como Qwen) alimentado exclusivamente por los datos verificados del `SharedMessagePool` para formular pistas pedagógicas sin revelar la jugada óptima.
* **Tablas de Finales Syzygy y Exportación PGN:** Resolución exacta de finales de hasta 7 piezas y guardado automático de partidas comentadas en formato `.pgn`.

---

## Autores

**Eduardo López Salinas**  
Escuela Superior de Cómputo (ESCOM) / Centro de Investigación en Computación (CIC) — Instituto Politécnico Nacional (IPN).

**Ricardo Barrón Fernández**  
Centro de Investigación en Computación (CIC) — Instituto Politécnico Nacional (IPN).

**Josue Guitierrez Andrade**  
Centro de Investigación en Computación (CIC) — Instituto Politécnico Nacional (IPN).