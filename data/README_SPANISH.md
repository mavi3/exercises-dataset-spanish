# Catálogo en español

Dos archivos que no vienen del repositorio original y que se agregaron acá:

| Archivo | Qué es |
| --- | --- |
| `exercises_spanish.json` | 1327 ejercicios con nombres, descripciones e instrucciones en español |
| `taxonomy_spanish.json` | Los valores de filtro: 10 partes del cuerpo, 19 músculos, 34 equipamientos |

Los textos salen de la API de [WorkoutX](https://workoutxapp.com) pedidos con
`lang=es`. Las imágenes son las de este mismo repositorio: cada ejercicio trae la
ruta de su archivo ya resuelta, así que no hay que cruzar nada contra el índice
original.

## Un ejercicio

```json
{
  "id": "0009",
  "name": "Fondos asistidos de pecho (de rodillas)",
  "bodyPart": "Pecho",
  "equipment": "Máquina de palanca",
  "target": "Pectorales",
  "secondaryMuscles": ["Tríceps", "Hombros"],
  "instructions": ["Ajusta la máquina a la altura deseada…"],
  "description": "Fondos asistidos de pecho (de rodillas) es un ejercicio…",
  "imagePath": "/images/0009-PAgTVaK.jpg",
  "gifPath": "/videos/0009-PAgTVaK.gif",
  "difficulty": "principiante",
  "mechanic": "multiarticular (compound)",
  "force": "empuje",
  "met": 4.5,
  "caloriesPerMinute": 5.5,
  "recommendedSets": "3",
  "recommendedReps": "8-12"
}
```

`imagePath` y `gifPath` son rutas dentro de este repositorio, no URLs: el prefijo
va aparte y lo arma quien consume el archivo. Repetirlo en cada ejercicio
agregaba 269 KB sobre menos de dos megas.

```
https://cdn.jsdelivr.net/gh/mavi3/exercises-dataset-spanish@<commit> + imagePath
```

El prefijo apunta a este repositorio y no al original porque las imágenes de
`5203` (Face pull en polea) se agregaron acá y allá no existen.

Los dos son `null` en dos ejercicios (`5202`, `5204`) que la API tiene y este
repositorio de imágenes no.

## Cómo consumirlo

```
https://cdn.jsdelivr.net/gh/mavi3/exercises-dataset-spanish@<commit>/data/exercises_spanish.json
```

Conviene fijar un commit en vez de usar `@main`: así el contenido no cambia solo.

## Atribución

Las imágenes y los GIF son © [Gym Visual](https://gymvisual.com/), igual que en
el repositorio original. Los textos en español son de WorkoutX.
