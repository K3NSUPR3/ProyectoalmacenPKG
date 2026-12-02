# StockScript · Plataforma Web de Aprendizaje y Compilador

Plataforma web interactiva para dar a conocer, aprender y ejecutar programas escritos en **StockScript**, un lenguaje de programación específico de dominio (DSL) orientado a la gestión y control de almacenes e inventarios.

Desarrollado para la asignatura **Lenguajes y Autómatas II** (Docente: M.S.C. Alma Lilia Núñez González).

---

## 1. Arquitectura del Sistema

La plataforma integra el intérprete original desarrollado en **Java + ANTLR4** con una interfaz web interactiva sin alterar la gramática ni la lógica del patrón Visitor original:

```
┌────────────────────────────────────────────────────────────────┐
│                  Frontend (HTML, CSS, JS)                      │
│  Módulo 1: Inicio · Módulo 2: Tutoriales · Módulo 3: Editor    │
└──────────────────────────────┬─────────────────────────────────┘
                               │ HTTP / JSON (/api/compile)
                               ▼
┌────────────────────────────────────────────────────────────────┐
│                Servidor Local Node.js (server.js)              │
│  Sirve la interfaz web y gestiona archivos/ejemplos (.stoc)    │
└──────────────────────────────┬─────────────────────────────────┘
                               │ stdin (código .stoc) / stdout (JSON)
                               ▼
┌────────────────────────────────────────────────────────────────┐
│             Backend Java (ANTLR4 + Patrón Visitor)             │
│  WebCompiler.java -> LanguageLexer -> LanguageParser ->        │
│  LanguageCustomVisitor.java (ejecución real y tabla símbolos)  │
└────────────────────────────────────────────────────────────────┘
```

---

## 2. Módulos de la Plataforma

1. **Módulo 1 · Inicio (Landing Page):** Identidad visual de StockScript, propósito del lenguaje, características principales, ejemplo rápido y navegación directa a tutoriales y editor.
2. **Módulo 2 · Tutorial Interactivo y Academia StockScript:** Explicación de tipos de datos (`lote`, `prom`, `palanca`, `etiqueta`, `mini`), operadores, condicionales (`ibox`, `eibox`/`iebox`, `ebox` con interruptor `[1]`/`[0]`), ciclos `auto` con separador `🐟` y niveles `[a]..[z]`, preguntas de comprobación rápida y botones **"Probar código"** que cargan los ejemplos directamente en el editor.
3. **Módulo 3 · Editor y Ejecución en Línea (`.stoc`):** Editor con numeración de líneas, botón **Compilar**, consola de salida, panel de errores (léxicos, sintácticos, semánticos y de ejecución con salto a la línea afectada), tabla de tokens, tabla de símbolos, botones para **Importar** (`.stoc` desde disco local), **Exportar** (`.stoc`), **Guardar/Abrir** y **Limpiar**.

---

## 3. Referencia del Lenguaje StockScript

### 3.1 Descripción general

StockScript es un lenguaje de programación diseñado específicamente para la automatización y control de tareas en un entorno de almacén o planta de producción. Su sintaxis es intuitiva y orientada a procesos industriales, utilizando terminología familiar como «lotes», «palancas» (interruptores), «etiquetas» y la «etiquetadora» para la salida de datos.

El lenguaje se ejecuta mediante un analizador generado por ANTLR 4 y un Visitor personalizado (`LanguageCustomVisitor.java`) que controla tanto el flujo de ejecución como la semántica de los interruptores y la anidación.

### 3.2 Características clave

- **Tipado estático:** los tipos de datos se declaran antes de usarlos en una lectura; una asignación a un identificador nuevo infiere su tipo.
- **Control de flujo industrial:** estructuras `ibox`, `eibox`/`iebox` y `ebox`.
- **Ciclos autonómicos:** estructura `auto` con control de anidación por niveles jerárquicos (`[a]` ... `[z]`).
- **Salida integrada:** la instrucción `etiquetadora(valor)` imprime en consola.
- **Depuración visual:** el sistema imprime el estado de memoria y las operaciones paso a paso en la consola.

### 3.3 Tipos de datos

| Tipo | Uso | Ejemplo |
| --- | --- | --- |
| `lote` | Números enteros (cantidad de productos) | `50` |
| `prom` | Números decimales (peso, precio) | `12.5` |
| `palanca` | Valores booleanos | `true`, `false`, `right`, `left` |
| `etiqueta` | Cadenas de texto entre comillas dobles | `"Stock Crítico"` |
| `mini` | Caracteres individuales entre comillas simples | `'A'` |

### 3.4 Sintaxis y estructuras

#### 3.4.1 Terminador de sentencia

Las sentencias simples (declaración, asignación e impresión) terminan con dos puntos `:`. Los bloques de control terminan con `}` y el incremento se escribe sin terminador.

#### 3.4.2 Declaración

Sintaxis: `[tipo] [identificador] = [valor]:`

```text
lote stockMinimo = 50:
```

#### 3.4.3 Asignación

Sintaxis: `[identificador] = [valor]:`

```text
stockMinimo = 100:
```

#### 3.4.4 Incremento

Sintaxis: `[identificador]++`

```text
stockMinimo++
```

#### 3.4.5 Impresión / salida

Sintaxis: `etiquetadora([expresion]):`

```text
etiquetadora(stockMinimo):
```

### 3.5 Estructuras de control: condicionales

El sistema de condicionales utiliza `ibox` (equivalente a `if`), `eibox` o su alias `iebox` (equivalente a `else if`) y `ebox` (equivalente a `else`). Lo más distintivo de StockScript es el **interruptor de control** entre corchetes, justo después de la condición:

- `[1]`: activa el bloque y evalúa la condición; si es verdadera, ejecuta el bloque.
- `[0]`: desactiva el bloque y lo trata como un comentario; omite por completo la evaluación y la ejecución.

Ejemplo:

```text
lote stock = 50:
ibox [a](stock > 60)[1]{
    etiquetadora("Stock optimo"):
} eibox [a](stock > 40)[1]{
    etiquetadora("Stock por debajo de 60 pero sobre 40"):
} ebox [a][1]{
    etiquetadora("Stock por debajo de 40"):
}
```

El nivel `[a]` indicado en cada bloque controla la anidación: los bloques internos deben usar el nivel siguiente (`[b]`, `[c]`, ...). Esta validación se comparte con los ciclos `auto`.

### 3.6 Estructuras de control: ciclos `auto`

Sintaxis: `auto [nivel][inicialización 🐟 condición 🐟 paso][interruptor]{ ... }`

- `[nivel]`: marcador jerárquico obligatorio, desde `[a]` hasta `[z]` (máximo 26 niveles). El primer bloque anidado debe ser `[a]`; dentro de él se espera `[b]`, y así sucesivamente. Usar `[b]` en la raíz o repetir `[a]` dentro de `[a]` produce un error semántico de anidación.
- `🐟` (`ALMACENADOR`): separador temático entre las tres partes de la cabecera; delimita la inicialización, la condición y el paso. No tiene efecto en tiempo de ejecución.
- `inicialización`: una expresión, por ejemplo `i = 1` o `i++`.
- `condición`: una comparación, por ejemplo `i <= 3`. Si se omite, se considera `true`.
- `paso`: únicamente la forma `[identificador]++`, por ejemplo `i++`. Si se omite, se reutiliza el incremento de la inicialización.
- `[interruptor]`: `[1]` ejecuta el ciclo; `[0]` valida la estructura pero omite el cuerpo.

Ejemplo válido con un ciclo `[a]` y otro `[b]` anidado:

```text
lote i = 1:
lote j = 1:
lote conteoLotes = 0:

// Ciclo nivel [a] (externo) con ciclo nivel [b] (anidado)
auto [a][i++ 🐟 i <= 3 🐟][1]{
    etiquetadora("Procesando pasillo"):
    etiquetadora(i):

    auto [b][j++ 🐟 j <= 2 🐟][1]{
        conteoLotes++
        etiquetadora(conteoLotes):
    }
}
```

Ejemplo inválido (el nivel esperado en la raíz es `[a]`):

```text
lote i = 1:

auto [b][i++ 🐟 i <= 3 🐟][1]{
    etiquetadora(i):
}
```

---

## 4. Tecnologías Utilizadas

- **Lenguaje e Intérprete (Backend):** Java (JDK), ANTLR 4.9.2 (`Language.g4` + `LanguageCustomVisitor.java`).
- **Servidor HTTP / API Local:** Node.js (módulos nativos `http`, `fs`, `path`, `child_process`, sin dependencias externas de npm).
- **Frontend:** HTML5, CSS3 (diseño responsivo con media queries) y JavaScript vanilla.
- **Control de Versiones:** Git / GitHub.

---

## 5. Requisitos e Instalación Local

### Requisitos previos
- **Java JDK** instalado y disponible en el `PATH` (`java` y `javac`).
- **Node.js** instalado (`node` y `npm`).
- Dependencias de ANTLR 4.9.2 en el repositorio local de Maven (`~/.m2/repository`).

### Ejecución local

#### Opción A: Script automático (Windows)
Haz doble clic en **`Iniciar_StockScript.bat`**. Automáticamente compilará las clases Java, iniciará el servidor local y abrirá el navegador en `http://localhost:3000`.

#### Opción B: Desde la terminal
```bash
cd PáginaWeb
npm start
```
Esto ejecuta `node scripts/build-java.js` (que compila los archivos Java y genera `compiler-java/classpath.txt`) y levanta el servidor en **`http://localhost:3000`**.

---

## 6. Modificaciones Técnicas Realizadas para Integrar el Backend

Respetando la restricción de **no reemplazar ni modificar la lógica original del intérprete** (`Language.g4` y `LanguageCustomVisitor.java`), únicamente se añadieron los siguientes componentes técnicos de integración:

1. **`stockscript/src/main/java/com/stockscript/WebCompiler.java`:**
   - Adaptador que lee el código fuente desde `stdin`, invoca a `LanguageLexer`, `LanguageParser` y `LanguageCustomVisitor`, captura la salida estándar (`System.out`), recolecta errores léxicos/sintácticos/semánticos/de ejecución y devuelve un JSON estructurado (`ok`, `diagnostics`, `tokens`, `salida`, `simbolos`).
2. **`PáginaWeb/scripts/build-java.js`:**
   - Script de compilación que compila las fuentes Java originales junto con `WebCompiler.java` y escribe el archivo `compiler-java/classpath.txt` con las rutas locales del equipo.
3. **`PáginaWeb/server.js`:**
   - Expone los endpoints REST locales:
     - `POST /api/compile` — Envía el código `.stoc` al subproceso Java (`WebCompiler`) con un límite de seguridad de 15 segundos y retorna el JSON.
     - `GET /api/examples` — Sirve los ejemplos predefinidos en `PáginaWeb/examples/`.
     - `GET/POST/DELETE /api/files` — Gestiona archivos `.stoc` guardados localmente.

---

## 7. Casos de Prueba Incluidos

Dentro de `PáginaWeb/examples/` y la Academia Interactiva se incluyen casos válidos e inválidos para verificar todas las fases:

1. **Declaraciones y aritmética (`01-declaraciones.json`):** Tipos `lote`, `prom`, `etiqueta`, `mini`, operaciones con paréntesis e impresión con `etiquetadora`.
2. **Condicionales e interruptor `[0]` (`02-condicionales.json`):** Evaluación de `ibox`/`eibox`/`iebox`/`ebox` y omisión de bloques desactivados con `[0]`.
3. **Ciclos `auto` anidados (`03-ciclos.json`):** Niveles jerárquicos `[a]` y `[b]` con separador `🐟`.
4. **Error semántico de anidación (`04-error-anidacion.json`):** Detecta el uso inválido de `[b]` en la raíz (esperaba `[a]`).
5. **Error de ejecución (`05-error-division.json`):** Detecta división entre cero en tiempo de ejecución.
6. **Importación y exportación `.stoc`:** Carga de archivos locales desde el explorador y descarga conservando la extensión `.stoc`.
7. **Programa inicial (`06-hola.json`):** Declaración y dos impresiones como punto de partida.
8. **Triángulo de Pascal (`07-pascal.json`):** Coeficientes binomiales completos desde `(a+b)^0` hasta `(a+b)^n`, incluido `C(n,n) = 1`, con ciclos anidados y concatenación de espacios.
9. **Factorial y suma de dígitos (`08-factorial.json`):** Cálculo de `10!` y extracción de dígitos sin operador módulo.
10. **Serie de Taylor para seno (`09-taylor-seno.json`):** Aproximación de `sin(x)` con términos alternos, recurrencia de factorial y potencias usando `prom`.
11. **Números primos hasta un límite (`10-primos.json`):** Divisibilidad con cota `d * d <= num`, variable booleana `esPrimo` y anidación `[a]`, `[b]` y `[c]`.

Los cuatro retos avanzados (07-10) también se muestran al final del Módulo 2, con botones **"Probar en el editor"** que cargan y compilan el ejemplo directamente.
