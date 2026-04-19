# Repo para EIEC - DevOps - UNIR

Este repositorio nos servirá para demostrar el uso de Git en la asignatura de EIEC y muchas cosas mas.

---

Los comandos del Makefile funcionarán en Linux y MacOS. En caso de usar Windows, necesitarás adaptarlos o ejecutarlos en una máquina virtual Linux.

## Ejecución

python3 main.py <filename> <dup>
  filename: **ruta** al fichero que contiene la lista de palabras, una por línea
  dup: **yes|no**, yes para eliminar palabras duplicadas, no para mantener la lista

1. Crea un archivo `words.txt` con una lista de palabras, una por línea, por ejemplo:
   ```
   apple
   banana
   apple
   cherry
   ```

2. Ejecuta el script para ordenar y eliminar duplicados:
   ```
   python3 main.py words.txt yes
   ```

   Salida esperada: `['apple', 'banana', 'cherry']` (ordenado alfabéticamente).

## Descripción del script

Este script en Python permite leer un fichero de texto con una lista de palabras (una por línea), ordenarlas alfabéticamente y opcionalmente eliminar duplicados.

### Funcionamiento

- Lee un archivo indicado por el usuario.
- Si el archivo no existe, usa una lista por defecto.
- Puede eliminar palabras duplicadas (opcional).
- Ordena la lista de palabras (ascendente por defecto).
- Muestra el resultado por consola.

### Uso

bash
python3 main.py <filename> <dup>

filename: ruta del archivo de texto.
dup: yes para eliminar duplicados, no para mantenerlos.

Ejemplo

bash
python3 main.py words.txt yes