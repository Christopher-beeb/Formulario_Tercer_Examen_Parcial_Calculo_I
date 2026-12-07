# Formulario Colaborativo — Tercer Parcial de Cálculo I

Este repositorio contiene el código fuente en LaTeX del **Formulario Oficial para el Tercer Parcial de Cálculo I**. Este documento será construido de manera colaborativa por todo el grupo y será el **único material de consulta impreso permitido durante el examen**.

📄 [**Ver Formulario Oficial Compilado (PDF)**](./Formulario_Tercer_Parcial_Calculo_I.pdf) *(se actualiza automáticamente con cada contribución aprobada)*.

## 1. Reglas de oro antes de empezar

1. **No edites directamente la rama `main`:** Todos los aportes se realizan mediante una copia personal (**Fork**) y una solicitud de revisión (**Pull Request**).

2. **Tu código debe compilar sin errores:** Cada vez que envíes una propuesta, GitHub compilará automáticamente el documento en LaTeX. Si aparece una cruz roja (`❌`), revisa tus llaves `{ }`, entornos o comandos antes de pedir revisión.

3. **Respeta el estilo matemático y las macros del curso:** Mantén la uniformidad tipográfica del documento al redactar tus resultados.

## 2. Convenciones de estilo y código LaTeX

Para que el formulario mantenga uniformidad visual y quepa limpiamente en dos columnas, sigue estas recomendaciones al redactar tus resultados:

### A. Entornos disponibles y creación de nuevos ambientes

Utiliza preferentemente los entornos ya definidos en el preámbulo del documento:

* `\begin{defi}[nombre] ... \end{defi}` — Para definiciones.

* `\begin{teo}[nombre] ... \end{teo}` — Para teoremas.

* `\begin{prop}[nombre] ... \end{prop}` — Para proposiciones.

* `\begin{coro}[nombre] ... \end{coro}` — Para corolarios.

* `\begin{obs}[nombre] ... \end{obs}` — Para observaciones o advertencias.

> **Nota sobre nuevos entornos:** Si el resultado que te fue asignado requiere un ambiente distinto que aún no exista en el preámbulo (por ejemplo, para enunciar un **Axioma**, **Lema** o **Ejemplo**), puedes definirlo en el preámbulo siguiendo exactamente la misma estructura visual y estilo de los entornos existentes.

### B. Macros y notación obligatoria

* **Conjuntos numéricos:** Usa `\R` para $\mathbb{R}$ y `\N` para $\mathbb{N}$.

* **Vecindad agujereada:** Usa `\vecper{r}{a}` para denotar la vecindad reducida de radio $r>0$ centrada en $a$.

* **Fracciones y límites:**

  * Usa `\dfrac{num}{den}` en lugar de `\frac` para que las fracciones mantengan un tamaño legible.

  * Usa `\displaystyle` antes de los límites escritos dentro de un párrafo (por ejemplo: `\(\displaystyle\lim_{x\to a}f(x)=L\)`).

* **Fórmulas matemáticas:** Usa `\( ... \)` para matemáticas en línea y `\[ ... \]` para ecuaciones centradas. Evita el uso de `$ ... $` y `$$ ... $$`.

### C. Redacción matemática

* **Cuantificadores anticipados:** Declara siempre los conjuntos y cuantificadores *antes* de escribir la desigualdad o ecuación.

  * *Incorrecto:* `\(f(x) > 0\) para todo \(x\in\vecper{\delta}{a}\).`

  * *Correcto:* `Para todo \(x\in\vecper{\delta}{a}\) se cumple que \(f(x) > 0\).`

* **Conclusiones explícitas:** En las propiedades de límites, incluye tanto la expresión con el operador $\lim$ como el valor resultante (por ejemplo: `\lim_{x\to a}(f+g)(x)=\lim_{x\to a}f(x)+\lim_{x\to a}g(x)=L_1+L_2`).

* **Ancho de columna:** Verifica en el PDF compilado que tus ecuaciones largas no se salgan del margen de la columna.

### Ejemplo de bloque bien redactado

```latex
\begin{teo}[límite de una suma]
  Sean \(a,L_1,L_2\in\R\), \(r>0\) y \(f,g:\vecper{r}{a}\to\R\).
  Si \(\displaystyle\lim_{x\to a}f(x)=L_1\) y \(\displaystyle\lim_{x\to a}g(x)=L_2\), entonces
  \[
    \lim_{x\to a}(f+g)(x)=\lim_{x\to a}f(x)+\lim_{x\to a}g(x)=L_1+L_2.
  \]
\end{teo}
```

## 3. Paso a paso para enviar tu contribución (sin instalar nada)

Todo el proceso se realiza directamente desde tu navegador web en GitHub:

### Paso 1: Ubica el resultado que te fue asignado

1. Durante la clase se te asignará el resultado o bloque específico que deberás redactar e integrar al formulario.

2. Verifica en qué sección del archivo `Formulario_Tercer_Parcial_Calculo_I.tex` corresponde ubicar tu contribución para mantener el orden lógico del curso.

### Paso 2: Crea tu copia del repositorio (`Fork`)

1. En la esquina superior derecha de esta página, haz clic en el botón **Fork**.

2. Confirma haciendo clic en **Create fork**. Esto creará una copia exacta del proyecto en tu cuenta personal de GitHub.

### Paso 3: Edita el archivo `.tex` en GitHub

1. En **tu fork**, abre el archivo `Formulario_Tercer_Parcial_Calculo_I.tex`.

2. Haz clic en el ícono del lápiz (**Edit this file**) en la esquina superior derecha del archivo.

3. Agrega tu código LaTeX en la sección correspondiente (y si creaste un nuevo entorno, inclúyelo también en el preámbulo siguiendo el estilo de los demás).

4. Haz clic en **Commit changes...**, escribe un mensaje descriptivo de tu aporte (por ejemplo: `feat: agregar teorema de unicidad del límite`) y confirma los cambios.

### Paso 4: Envía tu propuesta (`Pull Request`)

1. Regresa a la página principal de **tu fork** en GitHub.

2. Verás un aviso que dice *"This branch is 1 commit ahead of PabloJHH:main"*. Haz clic en el botón **Contribute → Open pull request**.

3. En la descripción del Pull Request, indica qué definición, axioma, proposición o teorema agregaste.

4. Haz clic en **Create pull request**.

## 4. ¿Qué pasa después de enviar tu Pull Request?

1. **Verificación automática y vista previa del PDF:** GitHub Actions compilará tu código automáticamente en unos 40 segundos:

   * Si aparece una **palomita verde (`✅`)**, tu código compiló sin errores. Para revisar cómo se ve tu aporte en dos columnas antes de que sea aprobado, entra a la pestaña **Checks → build_latex → Artifacts** y descarga el archivo `formulario-calculo1-pdf`.

   * Si aparece una **cruz roja (`❌`)**, haz clic en **Details** para ver en qué línea hubo un error de LaTeX, corrígelo en tu fork y el Pull Request se actualizará automáticamente.

2. **Revisión del profesor:** Revisaré la redacción matemática y el formato. Si es necesario ajustar algún detalle, te dejaré un comentario directamente en tu Pull Request para que lo corrijas.

3. **Integración oficial:** Una vez aprobado (**Merged**), tu aporte pasará a formar parte del archivo `Formulario_Tercer_Parcial_Calculo_I.pdf` oficial del curso.

### 💡 Tip si vas a hacer una segunda contribución más adelante

Antes de volver a editar tu fork para un segundo aporte, entra a la página principal de tu fork en GitHub y haz clic en **Sync fork → Update branch**. Así descargarás los cambios que hayan subido tus compañeros y evitarás conflictos de edición.
