# Clasificador-imagenes

## Descripción del proyecto

Este proyecto consiste en desarrollar un clasificador de imágenes utilizando Python, Google Colab y TensorFlow. Se utilizó el modelo MobileNetV2 para identificar y clasificar objetos mediante fotografías.

## Clases seleccionadas

El clasificador reconoce tres categorías:

- Kola Loka
- Lápiz
- Taza

## Dataset

Se utilizaron 90 imágenes en total, distribuidas de la siguiente manera:

| Clase | Cantidad de imágenes |
|---|---:|
| Kola Loka | 30 |
| Lápiz | 30 |
| Taza | 30 |
| **Total** | **90** |

## Modelo utilizado

- Arquitectura: MobileNetV2.
- Tamaño de imagen: 224 × 224 píxeles.
- Épocas de entrenamiento: 8.
- División del dataset: 80% entrenamiento y 20% validación.

## Resultados

La exactitud del modelo se evaluó mediante las gráficas de entrenamiento y validación, así como una matriz de confusión.

<img width="547" height="435" alt="image" src="https://github.com/user-attachments/assets/c4b7ff93-ebc4-4b20-af22-61e27f8c4500" />

<img width="551" height="438" alt="image" src="https://github.com/user-attachments/assets/ff087435-fab0-42d1-bc79-fffab1d0b173" />

## Exactitud de entrenamiento y validación :

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/9a57e87e-ecd0-4636-9ad7-b6a8e850d564" />

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/462b5912-0b92-4af2-9f33-43c358ce45b4" />

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/bea73364-8ce5-4554-96de-db6948ae2c2d" />

## Pruebas con imágenes nuevas

Se realizaron pruebas con cinco fotografías diferentes a las utilizadas durante el entrenamiento para comprobar la clasificación del modelo.

<img width="1560" height="1560" alt="5" src="https://github.com/user-attachments/assets/1f236564-3234-46f5-b017-ae9ea60d1107" />

<img width="1560" height="1560" alt="4" src="https://github.com/user-attachments/assets/549500f1-f9d4-457c-85cd-fa516b8d2145" />

<img width="1560" height="1560" alt="3" src="https://github.com/user-attachments/assets/03bc6b1f-d5b9-4378-9ad6-c2e9a4e976a3" />

<img width="1560" height="1560" alt="2" src="https://github.com/user-attachments/assets/99fbf6c0-6015-4bea-8eab-26648a07d73a" />

<img width="1560" height="1560" alt="1" src="https://github.com/user-attachments/assets/1aafba81-15e9-4664-8f68-fd3c9d2d3e81" />

**Resultados:** 

<img width="364" height="387" alt="5" src="https://github.com/user-attachments/assets/5e0ee83c-698e-43f6-b29a-edd26582c1f3" />

<img width="369" height="397" alt="4" src="https://github.com/user-attachments/assets/1abf1bfd-9421-45eb-8dda-fdf864d05105" />

<img width="357" height="373" alt="3" src="https://github.com/user-attachments/assets/1a7b4712-5769-4c54-bf5e-35622e9aa7f1" />

<img width="366" height="400" alt="2" src="https://github.com/user-attachments/assets/88bb1f94-900f-4231-a7a4-4eecc8ef4ebd" />

<img width="365" height="394" alt="1" src="https://github.com/user-attachments/assets/38a63001-06f9-4a8c-b66e-dcc81fed6d50" />

## Archivos del proyecto

- Notebook de Google Colab (`.ipynb`).
- Cinco fotografías de prueba.
