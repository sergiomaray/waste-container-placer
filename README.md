# Waste Container Placer

Proyecto de una hackathon de IA de la Universidad de Oviedo. El reto era colocar contenedores en un mapa para que la distancia total de las viviendas a su contenedor más cercano fuera lo menor posible.

## Cómo funciona

Python busca casillas libres junto a una carretera y envía a Gemini una selección de candidatas. Gemini propone coordenadas. El código comprueba que las posiciones sean distintas, libres y adyacentes a una carretera, y calcula la suma de distancias Manhattan. En cada intento, el modelo recibe información de la evaluación anterior y el programa conserva la mejor propuesta válida.

Está hecho en Python con LlamaIndex y la API de Gemini. Esta versión usa `gemini-3.5-flash-lite`.

## Cómo probarlo

Desde la carpeta del repositorio, instala las dependencias con Python 3.10 o posterior.

```bash
python -m pip install -r requirements.txt
```

Copia `.env.example` a `.env` y pon tu clave de Google AI Studio en `GOOGLE_API_KEY`. En PowerShell puedes usar `Copy-Item .env.example .env`.

```bash
python container_placer.py
python container_placer.py 0
python container_placer.py 1
python container_placer.py 2
python container_placer.py 3
python container_placer.py 4
```

El primer comando ejecuta el caso `0`. Se hacen cuatro intentos por defecto. Puedes añadir `--intentos 1` para una prueba rápida. Si se encuentra una solución válida, el programa crea `salidas/` y guarda un mapa con el nombre de la entrada. Repetir un caso sobrescribe su salida anterior.

## Casos

Los mapas `1.txt` a `4.txt` son los del proyecto original. El caso `0` es un mapa sintético para empezar.

| Caso | Archivo | Tamaño | Contenedores |
| --- | --- | --- | ---: |
| 0 | `0.txt` | 10 × 10 | 2 |
| 1 | `1.txt` | 20 × 21 | 3 |
| 2 | `2.txt` | 29 × 29 | 4 |
| 3 | `3.txt` | 40 × 40 | 5 |
| 4 | `4.txt` | 76 × 75 | 6 |

## Primeras pruebas con Gemini

Una ejecución por mapa con Gemini 3.5 Flash-Lite y cuatro intentos en cada una. La puntuación es la suma de distancias y se compara dentro del mismo caso. El tiempo total incluye la preparación del mapa, las llamadas al modelo y la validación.

| Caso | Propuestas válidas | Mejor puntuación | Tiempo total |
| --- | ---: | ---: | ---: |
| 0 | 4/4 | 26 | 8,72 s |
| 1 | 4/4 | 711 | 7,32 s |
| 2 | 4/4 | 1824 | 7,56 s |
| 3 | 4/4 | 4133 | 7,56 s |
| 4 | 4/4 | 21174 | 8,59 s |

Son resultados de una primera ejecución, así que los tiempos y las puntuaciones pueden variar al repetirla.

## Origen

Este proyecto se separó del [repositorio original de las hackatones](https://github.com/sergiomaray/ai-hackathon-gemini), donde se conserva el historial previo.
