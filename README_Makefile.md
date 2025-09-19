# 🏗️ Tutorial de Makefile

Este tutorial cubre los conceptos fundamentales de **Make**: targets, `.PHONY`, reglas patrón y el uso de caché incremental.

---

## 🧠 Conceptos Básicos

- **Makefile** es un archivo que describe cómo construir un proyecto.
- **Target** → el nombre de lo que quieres construir (archivo o tarea).
- **Regla** → define cómo generar el target a partir de dependencias.
- **Recipe** → comandos a ejecutar para construir el target.

Sintaxis general:
```makefile
target: dependencias
<TAB>comando1
<TAB>comando2
```

---

## 1️⃣ Ejemplo Básico

```makefile
saludo:
	@echo "Hola desde Makefile"
```

Ejecuta con:
```bash
make saludo
```

---

## 2️⃣ Targets con Dependencias

```makefile
main.o: main.c
	gcc -c main.c -o main.o

programa: main.o
	gcc main.o -o programa
```

---

## 3️⃣ Uso de `.PHONY`

`.PHONY` se usa para indicar que un target **no es un archivo**, sino una tarea.

```makefile
.PHONY: clean

clean:
	rm -f *.o programa
```

Así `make clean` siempre se ejecuta aunque exista un archivo llamado `clean`.

---

## 4️⃣ Reglas Patrón (Pattern Rules)

Permiten compilar múltiples archivos de forma genérica.

```makefile
%.o: %.c
	gcc -c $< -o $@
```

- `$<` → primera dependencia
- `$@` → nombre del target

---

## 5️⃣ Caché Incremental

Make solo reconstruye targets si alguna dependencia **ha cambiado**.  
Por ejemplo, si `main.c` no ha cambiado, `main.o` no se recompila.

Forzar recompilación:
```bash
make -B
```

---

## 6️⃣ Ejemplo Completo

```makefile
CC=gcc
CFLAGS=-Wall

OBJS=main.o utils.o

programa: $(OBJS)
	$(CC) $(CFLAGS) $(OBJS) -o programa

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

.PHONY: clean

clean:
	rm -f $(OBJS) programa
```

Ejecutar:
```bash
make        # Compila si hay cambios
make clean  # Borra binarios y objetos
```

---
