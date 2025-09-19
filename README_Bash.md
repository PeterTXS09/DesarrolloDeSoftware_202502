# 🖥️ Tutorial de Bash: grep, sed, awk, cut, sort, uniq, tr, tee, find

Este tutorial está diseñado para ejecutarse en **Ubuntu** o en **WSL (Windows Subsystem for Linux)**.  
Cubre los comandos básicos para el procesamiento de texto en Linux y está pensado para estudiantes de Ciencias de la Computación.

---

## 🧠 Conceptos Previos

- **Shell vs Terminal**  
  - **Shell**: intérprete de comandos (en Ubuntu/WSL suele ser `bash`).  
  - **Terminal**: aplicación que nos permite interactuar con el shell.

- **Sistema de archivos Linux**  
  - `/` → raíz del sistema.  
  - `/home/usuario` → carpeta personal.  
  - `/mnt/c` → disco C: de Windows en WSL.

- **Redirecciones**  
  - `>`  → sobrescribe archivo.  
  - `>>` → añade contenido a archivo.  
  - `|`  → conecta salida de un comando con entrada de otro.

Ejemplo:
```bash
cat archivo.txt | grep "error" > errores.txt
```

---

## 1️⃣ Preparación

Crear carpeta y archivo de práctica:

```bash
mkdir ~/bash-tutorial && cd ~/bash-tutorial

cat > datos.txt <<EOF
juan,25,peru
ana,19,chile
luis,32,argentina
ana,25,peru
EOF
```

---

## 2️⃣ grep – Buscar texto

```bash
grep "ana" datos.txt
grep -i "ANA" datos.txt     # Insensible a mayúsculas
grep -n "peru" datos.txt    # Muestra número de línea
grep -v "peru" datos.txt    # Excluye coincidencias
```

---

## 3️⃣ cut – Cortar columnas

```bash
cut -d',' -f1 datos.txt     # Solo el primer campo (nombre)
cut -d',' -f2 datos.txt     # Solo edad
cut -d',' -f1,3 datos.txt   # Nombre y país
```

---

## 4️⃣ sort – Ordenar resultados

```bash
sort datos.txt              # Ordena alfabéticamente
sort -t',' -k2 datos.txt    # Ordena por edad (columna 2)
sort -t',' -k3 datos.txt    # Ordena por país
```

---

## 5️⃣ uniq – Eliminar duplicados

> `uniq` solo elimina duplicados consecutivos, por lo que suele usarse junto con `sort`.

```bash
sort datos.txt | uniq
sort datos.txt | uniq -c    # Cuenta repeticiones
```

---

## 6️⃣ tr – Transformar caracteres

```bash
cat datos.txt | tr 'a-z' 'A-Z'    # Todo en mayúsculas
cat datos.txt | tr ',' '\t'       # Reemplaza comas por tabuladores
```

---

## 7️⃣ tee – Mostrar y guardar simultáneamente

```bash
grep "ana" datos.txt | tee salida.txt
```

---

## 8️⃣ find – Buscar archivos

```bash
find . -name "*.txt"        # Busca archivos .txt en carpeta actual
find /etc -type f -size +1M # Archivos mayores a 1MB en /etc
```

---

## 9️⃣ sed – Editar en flujo

```bash
sed 's/peru/mexico/' datos.txt     # Reemplaza primera coincidencia por línea
sed 's/peru/mexico/g' datos.txt    # Reemplaza todas las coincidencias
sed '/argentina/d' datos.txt       # Borra líneas con argentina
```

---

## 🔟 awk – Procesar columnas

```bash
awk -F',' '{print $1}' datos.txt           # Solo nombres
awk -F',' '{print $1 " tiene " $2 " años"}' datos.txt
awk -F',' '$2 > 20 {print $1, $3}' datos.txt  # Filtrar por edad > 20
```

---

## 🔗 Ejemplo final: encadenar comandos

Obtener **países únicos**, ordenados y en mayúsculas:

```bash
cut -d',' -f3 datos.txt | sort | uniq | tr 'a-z' 'A-Z'
```

Salida esperada:

```
ARGENTINA
CHILE
PERU
```

---

## 🖥️ Notas para WSL

- Para abrir el explorador de Windows desde WSL:
```bash
explorer.exe .
```

- Archivos de Windows están en `/mnt/c/Users/TuUsuario/...`.

Ejemplo usando `grep` en un archivo de Windows:

```bash
grep "error" /mnt/c/Users/TuUsuario/Desktop/logs.txt
```

---

## ✅ Conclusión

Estos comandos forman la base del procesamiento de texto en Linux.  
Practica combinándolos con **pipes (`|`)** para crear flujos de trabajo más complejos.

---
