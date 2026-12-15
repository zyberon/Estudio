---
tags: [linux, bash, yaml, terraform, heredoc]
---

# Heredoc y bloques de texto multilínea

Cómo se escribe un texto de varias líneas dentro de otra cosa en tres sitios que se mezclan a menudo: el shell, YAML y Terraform. Los tres resuelven el mismo problema con sintaxis distintas, y en el día a día aparecen anidados (un heredoc de bash dentro de un bloque de YAML, o un script de `user_data` dentro de Terraform).

[[#1. Resumen rápido|Resumen]] · [[#2. Heredoc en el shell|Shell]] · [[#3. Bloques escalares en YAML|YAML]] · [[#4. Heredoc en Terraform|Terraform]] · [[#5. Combinaciones habituales|Combinaciones]] · [[#6. Errores típicos|Errores]]

# 1. Resumen rápido

| | Shell (bash) | YAML | Terraform (HCL) |
| --- | --- | --- | --- |
| Nombre | *Here document* (heredoc) | *Block scalar* (bloque escalar) | Heredoc |
| Sintaxis | `<< EOF` … `EOF` | `\|` o `>` y texto indentado | `<<EOT` … `EOT` |
| Dónde termina | Línea que es exactamente la palabra de cierre | Cuando la indentación vuelve al nivel anterior | Línea que es exactamente la palabra de cierre |
| Quitar indentación | `<<-` quita **solo tabuladores** | Automático: se quita la indentación del bloque | `<<-` quita la indentación mínima común (espacios o tabuladores) |
| Variables | `$VAR`, `$(cmd)` se expanden; `<< 'EOF'` lo desactiva | No hay; el texto es literal | `${var}` y `%{ if }`; se escapan con `$${` y `%%{` |

La palabra de cierre (`EOF`, `EOT`…) es una convención: puede ser cualquier palabra mientras la de apertura y la de cierre coincidan.

# 2. Heredoc en el shell

Pasa el texto como **entrada estándar** del comando, como si lo hubieras escrito por teclado o leído de un fichero.

```bash
cat << EOF
hola
mundo
EOF
```

El shell lee línea a línea hasta encontrar una que sea **exactamente** `EOF`, sin espacios antes ni después. Esa línea no forma parte del texto.

## Crear un fichero

```bash
cat << EOF > /home/bob/config.txt
user=bob
home=$HOME
EOF
```

La redirección `> fichero` va en la misma línea que `<< EOF`. Para añadir al final en lugar de sobrescribir, `>>`.

Con `sudo` no sirve `sudo cat << EOF > /etc/fichero`, porque la redirección la hace tu shell sin privilegios. Se usa `tee`:

```bash
sudo tee /etc/app.conf > /dev/null << EOF
port=8080
EOF
```

## Expansión de variables

Sin comillas en la palabra de apertura, se expanden variables, `$(comandos)` y `$((aritmética))`:

```bash
NAME=bob
cat << EOF
hola $NAME, hoy es $(date +%A)
EOF
# hola bob, hoy es Tuesday
```

Con la palabra entre comillas (`'EOF'`, `"EOF"` o `\EOF`), el texto es literal. Es lo que quieres al generar otro script:

```bash
cat << 'EOF' > script.sh
#!/bin/bash
echo "Usuario: $USER"
EOF
```

## Indentar con `<<-`

`<<-` ignora los **tabuladores** al principio de cada línea, también en la de cierre. Permite indentar el bloque dentro de una función o un `if`. Con espacios no funciona: la línea de cierre con espacios delante no se reconoce y el heredoc no termina.

```bash
if true; then
	cat <<- EOF
		texto indentado con tabuladores
	EOF
fi
```

## Here-string `<<<`

Para una sola línea hay una forma corta, sin palabra de cierre:

```bash
grep bob <<< "alice bob carol"
```

# 3. Bloques escalares en YAML

YAML no tiene heredoc. Para texto de varias líneas usa los **bloques escalares**: un indicador (`|` o `>`) y debajo el texto indentado. El bloque termina cuando la indentación vuelve al nivel de la clave. No hay palabra de cierre ni variables: el texto es literal.

## Literal `|`: conserva los saltos de línea

```yaml
script: |
  linea 1
  linea 2
```

Resultado: `"linea 1\nlinea 2\n"`. Es el que se usa para scripts, configuraciones y certificados.

## Plegado `>`: une las líneas con espacios

```yaml
descripcion: >
  esto es
  una frase larga

  segundo párrafo
```

Resultado: `"esto es una frase larga\nsegundo párrafo\n"`. Las líneas seguidas se unen con un espacio, una línea en blanco se convierte en un salto de línea, y las líneas con más indentación que el resto conservan sus saltos. Sirve para textos largos, **nunca para scripts**.

## Salto de línea final (*chomping*)

Detrás de `|` o `>` se puede añadir un indicador que decide qué pasa con los saltos de línea del final:

| Indicador | Nombre | Resultado con `linea 1` / `linea 2` |
| --- | --- | --- |
| `\|` | *clip* (por defecto) | `"linea 1\nlinea 2\n"`: deja un solo salto final |
| `\|-` | *strip* | `"linea 1\nlinea 2"`: sin salto final |
| `\|+` | *keep* | Conserva todos los saltos finales, también las líneas en blanco |

`|-` es útil cuando el valor no debe acabar en salto de línea, como un token o una contraseña.

## Indentación

YAML quita la indentación del bloque, que se calcula a partir de la primera línea. Si la primera línea tiene que empezar con espacios, se indica la indentación con un número: `|2`.

## Las "variables" en YAML no son de YAML

`${{ secrets.TOKEN }}` en GitHub Actions o `{{ variable }}` en Ansible y Helm no los resuelve YAML: el YAML los guarda como texto y después la herramienta los sustituye.

# 4. Heredoc en Terraform

HCL tiene heredoc con una sintaxis casi igual a la de bash:

```hcl
resource "aws_instance" "web" {
  user_data = <<EOT
#!/bin/bash
echo "Entorno: ${var.env}" > /etc/motd
EOT
}
```

## Indentado `<<-`

A diferencia de bash, en Terraform `<<-` busca la línea con menos indentación y quita esa cantidad de todas las líneas, sean espacios o tabuladores. La indentación relativa se mantiene. La línea de cierre también puede ir indentada.

```hcl
resource "aws_instance" "web" {
  user_data = <<-EOT
    #!/bin/bash
    echo "Entorno: ${var.env}"
    if true; then
      echo "indentado"
    fi
  EOT
}
```

## Interpolación y escapes

- `${ ... }` inserta valores y `%{ ... }` admite directivas como `if` y `for`.
- **No hay forma de desactivar la interpolación** como el `'EOF'` de bash. Para que quede un `${` literal (por ejemplo, una variable de bash dentro de `user_data`) se escribe `$${`, y para `%{`, `%%{`.
- La barra invertida no escapa nada dentro de un heredoc: se queda tal cual.

```hcl
user_data = <<-EOT
  #!/bin/bash
  NAME="${var.name}"   # lo sustituye Terraform
  echo "$${NAME}"      # queda como ${NAME} y lo resuelve bash
EOT
```

`$NAME` sin llaves no hace falta escaparlo: Terraform solo interpreta `${`.

## JSON y YAML: mejor `jsonencode` y `yamlencode`

La documentación de Terraform desaconseja generar JSON o YAML con heredoc, porque es fácil romper la sintaxis. Es mejor construir el objeto en HCL y convertirlo:

```hcl
policy = jsonencode({
  Version   = "2012-10-17"
  Statement = [{ Effect = "Allow", Action = "s3:GetObject", Resource = "*" }]
})
```

Para textos largos con variables, `templatefile("ruta/plantilla.tftpl", { env = var.env })` lee la plantilla de un fichero en lugar de meterla inline.

# 5. Combinaciones habituales

## Heredoc de bash dentro de YAML (CI, Ansible)

```yaml
steps:
  - run: |
      cat << EOF > config.txt
      user=bob
      EOF
```

Aquí el `|` es de YAML y el `<< EOF` lo interpreta el shell cuando ejecuta el script. Funciona porque YAML quita la indentación del bloque, así que el `EOF` queda al principio de la línea en el script final. Con `>` no funcionaría: YAML uniría las líneas y el heredoc nunca terminaría.

## Script de bash dentro de Terraform

Ver el ejemplo de `user_data` de [[#Interpolación y escapes]]: cuidado con `${` de bash, que hay que escribir como `$${`.

# 6. Errores típicos

- **La palabra de cierre tiene espacios** (delante o detrás) en bash con `<<`: el heredoc no termina y el script da *unexpected end of file*.
- **Indentar con espacios y usar `<<-` en bash**: solo quita tabuladores. Muchos editores convierten los tabuladores en espacios.
- **Variables que se expanden sin querer** en bash: usa `<< 'EOF'`.
- **`sudo cat << EOF > /etc/...`** falla con *Permission denied*: usa `sudo tee`.
- **`>` en YAML para un script**: une las líneas. Para scripts siempre `|`.
- **`${VAR}` de bash en un heredoc de Terraform**: Terraform intenta resolverlo y falla. Escríbelo `$${VAR}`.
- **JSON con heredoc en Terraform**: una coma de más rompe el despliegue. Usa `jsonencode`.

Fuentes: `man bash` (sección *Here Documents*), [especificación de YAML 1.2, *Block Scalars*](https://yaml.org/spec/1.2.2/#81-block-scalar-styles) y [Terraform, *Strings and Templates*](https://developer.hashicorp.com/terraform/language/expressions/strings).
