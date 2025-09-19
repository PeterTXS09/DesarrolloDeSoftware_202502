# 🧪 Tutorial de Bats (Bash Automated Testing System)

**Bats** es un framework para pruebas automatizadas de scripts en Bash.

---

## 🧠 Conceptos Básicos

- Cada prueba es una función que comienza con `@test`.
- Usa comandos estándar de bash y aserciones con `[[ ... ]]` o `run`.

Instalación en Ubuntu/WSL:
```bash
sudo apt update
sudo apt install bats
```

---

## 1️⃣ Primer Test

Crear archivo `test_ejemplo.bats`:

```bash
#!/usr/bin/env bats

@test "saludo imprime Hola" {
  run ./saludo.sh
  [ "$status" -eq 0 ]
  [[ "$output" == "Hola" ]]
}
```

Ejecutar:
```bash
bats test_ejemplo.bats
```

---

## 2️⃣ Uso de `setup` y `teardown`

`setup` se ejecuta antes de cada prueba, `teardown` después.

```bash
setup() {
  touch temporal.txt
}

teardown() {
  rm -f temporal.txt
}

@test "archivo temporal existe" {
  [ -f temporal.txt ]
}
```

---

## 3️⃣ Aserciones Comunes

```bash
@test "compara cadenas" {
  run echo "Hola Mundo"
  [[ "$output" =~ "Mundo" ]]
}

@test "compara números" {
  run bash -c "echo 5"
  [ "$output" -eq 5 ]
}
```

---

## 4️⃣ Integración con Makefile

Puedes agregar un target en Makefile para ejecutar pruebas:

```makefile
.PHONY: test

test:
	bats tests/
```

Así puedes correr:
```bash
make test
```

---
