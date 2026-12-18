# Informe del CJC sobre propuestas para el PND

Proyecto LaTeX para editar en Overleaf. El Informe 07 de la serie *Informes sobre la Productividad en Colombia*, de enero de 2027, presenta cuatro propuestas para el Plan Nacional de Desarrollo 2026–2030.

| N.º | Propuesta | Etiqueta en LaTeX |
|---|---|---|
| 1 | Gestión financiera e inteligencia artificial para las mipymes en Fábricas de Productividad | `prop:1` |
| 2 | Cofinanciar junto al sector privado iniciativas de investigación | `prop:2` |
| 3 | Crear centros de formación técnica y tecnológica sin ánimo de lucro bajo dirección empresarial | `prop:12` |
| 4 | Una educación posmedia que funcione como sistema | `prop:otras4` |


La propuesta 1 incorpora el aporte del Consultorio Contable Javeriano. Las etiquetas `prop:4` y `prop:otras1` también remiten a esa sección. iNNpulsa hará seguimiento a los seis y a los doce meses. El DNP coordinará la evaluación de impacto en el marco de Sinergia.

La propuesta 2 conserva los subsidios al empleador para los doctorados industriales y la financiación durante el período de investigación acordado. A partir de la promulgación de la ley del PND, MinCiencias tendrá seis meses para publicar las reglas y doce para abrir la primera convocatoria pública de cada modalidad.

La propuesta 3 crea un programa que el SENA ejecutará durante la vigencia del PND. Las empresas y los gremios tendrán la mayoría de los votos en la junta de cada centro y sus aportes serán voluntarios. El SENA podrá financiar los centros con parte de sus recursos fiscales y subsidiar total o parcialmente la matrícula de sus programas propios. El Ministerio del Trabajo preparará el proyecto de decreto que reglamente el acceso a los recursos del programa. El Gobierno nacional expedirá el decreto en seis meses y el SENA abrirá las primeras convocatorias en doce meses. Ambos plazos se cuentan desde la promulgación de la ley. El DNP coordinará la evaluación independiente. La propuesta 4 recoge los aportes del Laboratorio de Economía de la Educación sobre el reconocimiento de aprendizajes en la educación posmedia. Los centros aplicarán estas reglas desde la primera cohorte.

El informe propone cuatro artículos para la ley del PND. Su numeración coincide con la de las propuestas. El artículo 1 corresponde a Fábricas de Productividad, el 2 a los acuerdos de investigación aplicada y los doctorados industriales, el 3 a los centros de formación y el 4 a la educación posmedia. El artículo 2 adapta el [artículo 3 de la versión del 17 de noviembre](https://github.com/oliverpardo1979/Informe-CJC-PND/blob/6a675b553f5f9bf1421777d040b4f76c9f29d589/Paper/sections/Propuestas.tex#L114-L126). La [comparación con las Bases del 13 de noviembre](material_complementario/Comparacion_Bases_PND_2026-11-13.md) sigue el orden del informe.

## Textos conservados en comentarios

Se conservan las propuestas anteriores y sus enlaces. Buscar `INICIO PROPUESTA SILENCIADA` y la etiqueta correspondiente. Los números de las versiones anteriores no siempre coinciden con la numeración actual del PDF.

| Texto | Etiqueta | Archivo de `Paper/sections/` |
|---|---|---|
| Evaluación de beneficios tributarios | `prop:gasto` | `Propuestas.tex` |
| Acciones de las SAS en bolsa | `prop:11` | `Propuestas.tex` |
| Historial financiero-productivo del productor rural | `prop:otras2` | `PropuestasOtrasIniciativas.tex` |
| Financiación por etapas para Jóvenes Milagro | `prop:otras3` | `PropuestasOtrasIniciativas.tex` |
| Bioeconomía y economía circular | `prop:otras5` | `PropuestasOtrasIniciativas.tex` |

Para recuperar una propuesta, retirar el primer signo de comentario de cada línea del bloque, reactivar su entrada en el resumen y las referencias necesarias y revisar la numeración de artículos y el número de propuestas. Los pasajes de la anterior propuesta de financiación sobre acreditación y facturas se conservan en `Propuestas.tex`, bajo `INICIO COMPONENTES SILENCIADOS`. La propuesta salarial, la contratación pública y los demás bloques silenciados en revisiones anteriores siguen comentados.

Cada propuesta distingue su aporte a las Bases de su justificación, que reúne el argumento colombiano y un cuadro de referentes internacionales. La referencia a Pardo y Orozco (2026), *Inteligencia Artificial y Empleo en Colombia*, se conserva comentada en la bibliografía porque no se cita en el texto visible. El informe sigue siendo la versión extensa. La versión para la facultad requiere seleccionar como máximo cinco propuestas y sintetizarlas en no más de tres páginas.

La revisión de lectura del 27 de octubre adapta las explicaciones para un director o subdirector del DNP con experiencia en política pública, sin conocimientos especializados de IA. Presenta los términos antes de utilizarlos y distingue los instrumentos que podrían confundirse. La revisión del 16 de noviembre también ajusta el articulado para corresponder a los mecanismos expuestos en cada propuesta.

## Edición en Overleaf

1. Sincronizar este repositorio desde la integración GitHub del proyecto de Overleaf o importar su ZIP como un proyecto nuevo.
2. Seleccionar `main.tex` como documento principal y **pdfLaTeX** como compilador.
3. Compilar. No se requiere BibTeX, archivos externos ni ejecución de scripts. Las citas de programas e informes enlazan a referencias completas en `Paper/sections/Referencias.tex`. En los cuadros de referentes internacionales, los enlaces abren directamente las fuentes y las referencias completas permanecen en la bibliografía. Solo se muestran las fuentes citadas o mencionadas en el texto visible, incluido el articulado. Las demás se conservan comentadas, con sus enlaces originales. Las normas mantienen sus enlaces directos.

## Archivos

- `main.tex` reúne las partes del informe.
- `Paper/configuracion.tex` contiene el formato, el título, la autoría, la fecha y el número del informe.
- `Paper/sections/Portada.tex` identifica las propuestas como propias del CJC, reconoce los aportes del Consultorio Contable Javeriano y del Laboratorio de Economía de la Educación y atribuye a los autores la responsabilidad exclusiva por el contenido.
- `Paper/sections/ResumenEjecutivo.tex` presenta las cuatro propuestas visibles en el mismo orden que el cuerpo.
- `Paper/sections/Introduccion.tex` conserva comentados la nota introductoria y el cuadro de aportes. Las propuestas 1 y 4 reconocen esos aportes en el cuerpo del informe.
- `Paper/sections/Propuestas.tex` contiene las propuestas 1 a 3 y sus artículos para la ley del PND. A continuación incluye `EducacionPosmedia.tex`.
- `Paper/sections/EducacionPosmedia.tex` desarrolla la cuarta propuesta con aportes del Laboratorio de Economía de la Educación e incluye el artículo 4.
- `Paper/sections/PropuestasOtrasIniciativas.tex` conserva en comentarios las propuestas anteriores y la sección «Otras propuestas de la Facultad», incluido su cuadro.
- `Paper/sections/Referencias.tex` contiene las fuentes citadas o mencionadas en el texto visible, incluidas las normas. La revisión del 17 de noviembre comentó otras 17 entradas sin uso, sin borrar su contenido ni sus enlaces. Las referencias de propuestas silenciadas que ya estaban comentadas permanecen así.
- `Paper/sections/MaterialComplementario.tex` contiene una nota breve con enlaces a la matriz de Jorge Orozco y al cuadro de comparación con las Bases, sin título ni entrada en la tabla de contenido.
- `Paper/sections/NotaIA.tex` contiene la nota de uso de IA, al final del informe.
La fecha de la portada y el número que se muestra en la portada y los encabezados se modifican en `Paper/configuracion.tex`, con `\reportdate` y `\reportnumber`.

La fecha de la portada se modifica en `Paper/configuracion.tex`.

## Material complementario

[Matriz de políticas e iniciativas de inteligencia artificial de Jorge Orozco](material_complementario/Matriz_politicas_IA_Jorge_Orozco_2026-10-21.xlsm). Archivo Excel en formato `.xlsm`, versión consultada el 21 de octubre de 2026, con todas las filas visibles. Contiene las hojas «Matriz evidencia», «Resumen» y «Criterios», y permite consultar experiencias internacionales, instrumentos y fuentes oficiales. El archivo se conserva sin modificar su contenido.

La matriz también está enlazada desde el informe, después del cuerpo de las propuestas y antes de la nota final de uso de IA.

## Dónde editar títulos, subtítulos y artículos

- El resumen se edita en `Paper/sections/ResumenEjecutivo.tex`. La introducción se conserva en comentarios en `Paper/sections/Introduccion.tex`.
- Título y subtítulo de portada, en `Paper/configuracion.tex`, comandos `reporttitle` y `reportsubtitle`.
- Títulos de las propuestas en `Paper/sections/Propuestas.tex` y `Paper/sections/EducacionPosmedia.tex`, con `\section{...}`.
- Las cuatro subsecciones se editan con `\subsection{...}`. Los cuadros de referentes se encuentran en entornos `longtable`. Los artículos están en recuadros `mdframed`.
- Los artículos de la reforma pensional se conservan completos, comentados dentro de la propuesta original 8.

## Desarrollo jurídico de la versión original de diez propuestas

La versión original incorporó, con corte de consulta del 26 de octubre de 2026, la revisión de los PND de 2015, 2019 y 2023, las normas sectoriales colombianas y los referentes legales de Reino Unido, Singapur, Canadá, Estados Unidos y la Unión Europea. Los párrafos siguientes describen esa versión y su numeración original. La selección visible actual y la forma de recuperar los textos comentados se explican al comienzo de este archivo.

Los artículos 1 a 7 desarrollan las primeras seis propuestas y los artículos 16 y 17 corresponden a la novena y la décima. Los artículos 8 a 15 corresponden a la octava propuesta y modifican directamente las disposiciones legales, con reglas de transición. Se eliminó el artículo que se limitaba a ordenar la presentación posterior de otro proyecto de ley. Los recuadros contienen únicamente el texto normativo. La justificación, los referentes y las condiciones para radicar están fuera de ellos. La numeración debe ajustarse a la que adopte el proyecto de ley del PND.

La inclusión de los artículos en la ley del PND requiere conexión directa e inmediata con programas específicos de las Bases y del plan de inversiones. El bloque pensional exige una justificación especial por su carácter permanente. Si no se demuestra esa conexión, deberá tramitarse por la vía legislativa ordinaria. También requiere actualizar concordancias al radicar, revisar derechos y evaluar efectos fiscales y actuariales. El artículo 13 fija un mínimo inicial de capital de $2.000 millones, con actualización por IPC después de su aplicación. El monto es una propuesta del CJC y requiere un estudio de suficiencia y de los requisitos que seguirían aplicando por las demás actividades autorizadas. La nota de uso de IA permanece al final del informe.

## Formato de referencia

Se reutilizaron el logo, la serie, la portada, el recuadro del resumen y los encabezados de los proyectos [Informe Actividades](https://github.com/oliverpardo1979/Informe_Actividades), [Informes departamentales](https://github.com/oliverpardo1979/Informes-departamentales), [Informe Tamaño](https://github.com/oliverpardo1979/Informe_Tamano) e [Informe Educación](https://github.com/oliverpardo1979/Informe_Educacion). Los textos de propuestas silenciadas se conservan en los archivos fuente.

## Verificación de referentes internacionales

La [verificación de referentes internacionales](material_complementario/Verificacion_referentes_internacionales.md), realizada el 27 de octubre de 2026, detalla qué componente de cada propuesta está respaldado por las fuentes primarias y qué elementos corresponden a la adaptación del CJC.

## Uso de inteligencia artificial

La nota al final del informe identifica el uso de IA generativa en la búsqueda de antecedentes y la redacción. Los autores asumen la responsabilidad por el contenido.

## Jerarquía de secciones

Después del resumen ejecutivo y la tabla de contenido empieza la propuesta 1. Cada propuesta tiene cuatro subsecciones numeradas. Las referencias y la nota de uso de IA aparecen después de la propuesta 4. Los enlaces al material complementario se encuentran al final de las referencias.
