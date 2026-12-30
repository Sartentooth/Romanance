# Proyecto de aplicación para emergencias y preparación familiar

**Estado:** definición inicial, sin implementación autorizada todavía.  
**Nombre:** descriptivo y provisional.  
**Revisión:** alcance actualizado; reemplaza la definición conjunta de aplicación y cargador solar.  
**Fecha:** 3 de diciembre de 2026.  
**Responsable de producto:** Sebastián (Sarten).

## 1. Instrucciones para Codex: organización, gestión y asistentes de IA

Este documento es el punto de partida del proyecto. Codex deberá leerlo completo, preservar las decisiones del responsable y convertirlo en una estructura de trabajo mantenible. Las ideas propuestas no deben interpretarse como decisiones técnicas definitivas. **Alcance obligatorio:** aplicación móvil y planilla universal. El cargador solar pasó a ser un proyecto personal independiente; no investigar, diseñar, planificar, presupuestar ni asignar asistentes para desarrollarlo en este proyecto. El desarrollo comienza cuando el responsable indique que se avance; por ahora este documento consolida la iniciativa.

### 1.1. Primera etapa: organizar antes de implementar

1. Revisar el entorno de trabajo, repositorios, archivos, instrucciones existentes y herramientas disponibles. Verificar versiones, permisos y dependencias; no asumir que todos los servicios o capacidades de IA están habilitados.
2. Recuperar los documentos de la investigación familiar ya realizada y catalogar sus fuentes. Si faltan archivos, solicitar sólo los necesarios.
3. Proponer una estructura de repositorio, un plan de entregas y un documento `AGENTS.md` que explique las reglas del proyecto a todos los asistentes. No sobrescribir instrucciones existentes sin revisar su contenido.
4. Elaborar un backlog priorizado, con dependencias, criterios de aceptación, riesgos, responsables y estado de cada tarea. Distinguir descubrimiento, prototipo, validación y lanzamiento.
5. Mantener un registro de decisiones de arquitectura (ADR), fuentes, cambios, pruebas y pendientes. Las decisiones del usuario prevalecen sobre propuestas de agentes.
6. Evaluar alternativas tecnológicas con documentación oficial vigente, especialmente para la aplicación móvil, almacenamiento local, meteorología. No elegir un framework, proveedor, modelo de IA o arquitectura de software sólo por conveniencia.

### 1.2. Asistentes de IA: evaluación y configuración

Codex actuará como coordinador técnico y responsable de integrar cambios. Antes de incorporar otros asistentes, deberá comprobar si conviene utilizar agentes internos de Codex, herramientas especializadas, asistentes externos, MCP o automatizaciones. No incorporar servicios redundantes ni pagar suscripciones sin una justificación y autorización explícita.

Evaluar los siguientes roles; pueden ser funciones asumidas por un mismo agente o agentes separados según disponibilidad y complejidad:

| Rol | Responsabilidad | Entregable verificable |
|---|---|---|
| Coordinación y arquitectura | Plan, interfaces, dependencias, integración, seguimiento. | Backlog, ADR, entregas revisadas. |
| Investigación documental | Revisar fuentes oficiales y diferencias regionales. | Catálogo trazable, fecha de revisión, referencias y límites. |
| Desarrollo móvil | Interfaz, lógica local, persistencia, modo offline y sincronización opcional. | Aplicación instalable, código y pruebas. |
| Datos y meteorología | Catálogo de elementos, reglas de cálculo, fuentes de alertas y caché. | Esquemas de datos, adaptadores y pruebas de frescura. |
| UX y accesibilidad | Flujos simples, uso bajo estrés, legibilidad y accesibilidad. | Prototipos, escenarios y revisión de usabilidad. |
| Seguridad, privacidad y QA | Revisar fallas, datos sensibles, funcionamiento offline y riesgos de las recomendaciones. | Informe de hallazgos, pruebas reproducibles y bloqueos de lanzamiento. |
| Documentación y publicación | Manuales, licencias, instalación y contribuciones. | Documentación actualizada y entregables reproducibles. |

**Instrucción específica:** para cada asistente o herramienta recomendada, Codex deberá entregar una ficha de incorporación con nombre y propósito, motivos de selección, requisitos, costo o consumo previsto, permisos mínimos, instalación/configuración paso a paso según el entorno real, documentación oficial vigente, ejemplo de tarea, formato de salida, forma de probar que funciona y procedimiento para retirarlo. Si una plataforma admite perfiles de agente o archivos de configuración, generar los archivos correspondientes según su documentación vigente. Si no existe esa capacidad, utilizar instrucciones de rol y tareas separadas; no inventar sintaxis ni afirmar que fueron configuradas herramientas que no se pudieron verificar.

Los asistentes deben trabajar con alcance acotado y coordinarse mediante documentos y contratos de interfaz, asignaciones explícitas y ramas o worktrees aislados cuando corresponda. No editar simultáneamente los mismos archivos sin coordinación. Cada tarea debe tener evidencia de validación y una revisión antes de integrarse. Codex deberá resolver conflictos, conservar avances y señalar decisiones que requieran intervención humana. La IA no sustituye la revisión de personas capacitadas en primeros auxilios y protección civil.

Los asistentes de desarrollo no son una dependencia de la aplicación final: las funciones esenciales deberán operar mediante datos y reglas verificables aun sin servicios de IA, suscripciones ni internet. Una futura función de IA para sugerir equivalencias deberá evaluarse aparte; no podrá inventar recomendaciones de emergencia ni medicamentos ni sustituciones no respaldadas.

### 1.3. Reglas de trabajo

- Usar control de versiones Git, cambios pequeños y revisables y ramas según necesidad. Crear repositorios públicos, publicar, contratar servicios sólo cuando exista autorización específica.
- Mantener un catálogo único de elementos, cantidades, reglas y referencias. Evitar duplicar datos entre inventario, calculadoras, guías, exportación y generador de kits.
- Priorizar soluciones reversibles, estándares abiertos, documentación reproducible y componentes reemplazables.
- Guardar credenciales fuera del repositorio; utilizar variables de entorno y ejemplos sin secretos. Limitar acceso de agentes y conectores. Trabajar con datos familiares ficticios en pruebas.
- No usar datos de salud, ubicación ni documentos familiares reales como insumos de servicios externos sin autorización informada.
- Mantener un registro de riesgos y criterios de no lanzamiento. Verificar guías, normas, fuentes y licencias cuando se adopten; registrar fecha, alcance, jurisdicción y limitaciones.
- Comunicar avances, bloqueos y decisiones materiales. Autonomía para tareas autorizadas y reversibles; no para introducir gastos, publicar, modificar datos reales o comprometer seguridad sin revisión.
- No afirmar que una función es segura o certificada sólo porque compila o pasa una simulación. Conservar resultados de pruebas reales y sus condiciones.

### 1.4. Estructura inicial sugerida

```text
proyecto-emergencias/
  AGENTS.md
  README.md
  docs/
    producto/
    fuentes/
    decisiones/
    privacidad/
    pruebas/
  data/
    catalogo/
    reglas/
    regiones/
  apps/
    mobile/
  tools/
    planilla-universal/
  tests/
  CONTRIBUTING.md
```

La estructura es una propuesta, no una obligación de usar un monorepo. Codex deberá justificar si conviene separar repositorios, licencias y ciclos de publicación.

## 2. Visión general

Crear herramientas de utilidad social para que cualquier familia pueda prepararse para emergencias cotidianas o de mayor alcance: cortes de luz, tormentas, inundaciones, incendios, interrupciones del agua u otras situaciones contempladas por organismos de protección civil. En particular, se busca reducir barreras económicas y aprovechar recursos ya disponibles en los hogares.

La iniciativa de utilidad social se centra en la aplicación móvil de preparación familiar y la planilla universal como prototipo de sus reglas. El cargador solar queda reservado a un proyecto personal independiente y no constituye una dependencia, objetivo de desarrollo ni fuente de financiación de esta iniciativa.

## 3. Aplicación móvil

### 3.1. Requisitos planteados por el responsable

- Aplicación sencilla para celulares, útil para familias de diferentes tamaños.
- Plan de emergencia adaptado al grupo familiar y a los riesgos de la región, utilizando información climática y advertencias disponibles.
- Generador de mochila, botiquín y reserva familiar, con capacidad de aprovechar lo que ya se tiene en casa.
- Seguimiento de elementos disponibles, cantidades, faltantes, ubicación y vencimientos.
- Operación tanto online como offline. Las funcionalidades esenciales deben funcionar incluso si se corta internet.

### 3.2. Principios propuestos para ratificar

- Acceso gratuito a la aplicación, sin publicidad ni registro obligatorio.
- Interfaz en español inicialmente, lenguaje claro, sin alarmismo, accesible y adaptable a otros países.
- Datos personales locales por defecto; sincronización y copias externas opcionales, sujetas a consentimiento.
- Exportar e imprimir el plan y el inventario para poder consultarlos sin celular.
- Recomendaciones trazables a fuentes confiables. Separar cantidades oficiales, cálculos derivados y propuestas de organización.

### 3.3. Módulos funcionales

**Perfil familiar:** número de integrantes, edades, necesidades específicas que decidan informar, dietas y alergias, mascotas si corresponde, ubicación aproximada o región seleccionada manualmente, tipo de vivienda y medios de transporte. No exigir información sensible para comenzar. Diferenciar datos ausentes de respuestas negativas.

**Generador de kits:** permitir configurar horizonte temporal (por ejemplo, salida rápida, tres días y reserva domiciliaria), riesgo y circunstancias. Calcular objetivos por persona, por hogar, por necesidad personal o por escenario. Presentar prioridades, fundamento y alternativas. No fijar cantidades de medicamentos, peso máximo de carga infantil ni calorías individuales sin respaldo y contexto adecuados. Marcar necesidades pendientes de revisión profesional.

**Inventario y kit desde casa:** registrar primero objetos existentes; relacionarlos con necesidades del catálogo. Reconocer equivalencias sólo cuando sean justificadas. Mostrar cobertura real, faltantes, productos vencidos y próximos a vencer, ubicación y propuestas de compra por prioridad. Evitar contar dos veces un recurso compartido; gestionar lotes o vencimientos individuales. Un elemento vencido no debe aparecer como disponible. Permitir descartar ítems no aplicables sin ocultar necesidades esenciales aún sin resolver.

**Alimentos y agua:** opciones listas para consumir, alternativas que necesitan agua o cocción, menú editable, compra por envases, porciones y conservación. Diferenciar autonomía calculada de capacidad real de transporte y reposición de agua. El conteo de envases no certifica suficiencia nutricional. No tratar un filtro o pastilla como litros de agua ya disponibles.

**Clima y alertas regionales:** evaluar fuentes oficiales de Argentina (por ejemplo, Servicio Meteorológico Nacional y organismos de protección civil) y proveedores de datos verificables. No dar por hecho que ofrecen una API pública, gratuita o apta para redistribución: investigar acceso, licencias, frecuencia, cobertura y condiciones. Permitir ubicación manual y almacenar el último boletín con origen, emisión, vigencia y momento de descarga. Una alerta antigua debe indicar claramente su estado; falta de datos no equivale a ausencia de peligro. La app no sustituye órdenes de autoridades ni servicios de emergencias.

**Plan familiar:** contactos, puntos de encuentro, destino alternativo, rutas, tareas, reparto de carga, simulacro, revisión periódica y lista imprimible. Evitar ofrecer rutas como seguras en tiempo real si no hay información suficiente. Permitir recordatorios locales de revisión y vencimiento, sin depender de conexión continua.

### 3.4. Offline como requisito de arquitectura

| Función | Offline | Online |
|---|---|---|
| Perfil, inventario, cálculos, kit y botiquín | Sí | Sí |
| Plan, contactos y guías instaladas | Sí | Sí |
| Recordatorios locales y exportación | Sí | Sí |
| Alertas y contenido regional descargado | Sí, con fecha y vigencia | Sí, actualizado cuando la fuente responde |
| Meteorología y advertencias nuevas | No | Sí, según disponibilidad |
| Sincronización opcional y actualización del catálogo | No | Sí |

Diseñar persistencia local, actualización versionada del catálogo, manejo de datos obsoletos y recuperación tras cierres inesperados. Evaluar capacidad real de almacenamiento, copias de seguridad, migraciones y funcionamiento en teléfonos de recursos modestos. Probar en modo avión, con conexión intermitente, sin permisos de ubicación y sin cuenta. No presentar una alerta almacenada como recién emitida.

### 3.5. Catálogo central y motor de reglas

Diseñar un esquema versionado para cada entrada: identificador estable; categoría; finalidad; prioridad; unidad; criterio de cantidad; población o condición de aplicación; alternativas compatibles; requisitos de conservación; límites y precauciones; región; fuente e identificación de versión; fecha de revisión. Los inventarios personales referencian identificadores, no copias independientes de la lista oficial.

Separar el catálogo documental del motor de reglas y las preferencias familiares. Permitir cambios de fuente y actualización de reglas con migración y trazabilidad. Resolver conflictos entre guías conservando jurisdicción, alcance y diferencias, sin promediar cifras incompatibles. El cálculo debe explicar por qué aparece cada elemento y qué falta para darlo por resuelto.

## 4. Segunda planilla: generador universal de planes

El responsable planteó crear una segunda planilla similar a la familiar original pero adaptable a hogares de diferentes tamaños. Se propone utilizarla como prototipo funcional del catálogo y motor de reglas antes de programar la aplicación. No modificar ni reemplazar la planilla específica de la familia de cuatro.

La nueva planilla deberá permitir ingresar tamaño y composición del hogar, horizontes, cantidades disponibles, fechas, ubicación, condiciones y necesidades personales. Recalcular metas justificadas y faltantes; contemplar recursos compartidos, alternativas, elementos no aplicables y artículos sin una cantidad oficial. Incorporar controles, fuentes y plan familiar editable, de forma que agregar integrantes no multiplique indiscriminadamente todas las filas del botiquín.

Validar escenarios de una persona, cuatro personas y hogares mayores, necesidades condicionales, datos incompletos, inventario vencido y cambio de horizonte. La app y la planilla deberán aplicar reglas equivalentes con un catálogo común o un mecanismo verificable de exportación. Esta planilla aún no está solicitada como entrega inmediata: constituye una etapa propuesta.

## 5. Sostenibilidad e impacto social

Propuesta: ofrecer software y documentación accesibles y estudiar mecanismos de sostenibilidad acordes con el propósito social. Priorizar acceso gratuito, sin publicidad ni registro obligatorio, como principios pendientes de ratificación. Evaluar licencias, costos de mantenimiento y colaboración con organizaciones comunitarias, escuelas y especialistas de protección civil, sin afirmar avales inexistentes. La aplicación será independiente de cualquier producto físico.

## 6. Investigación de base y fuentes

La conversación ya produjo `Guia_emergencia_familiar.pdf` (16 páginas) y `Control_emergencia_familiar.xlsx` (seis hojas), específicos para dos adultos y dos jóvenes de 14 y 20 años. Se trabajó con 20 fuentes; consultar los archivos originales para recuperar el conjunto y su fecha. Entre las referencias principales:

- [SINAGIR: kit de emergencias](https://www.argentina.gob.ar/sinagir/kit-de-emergencias) y [plan familiar](https://www.argentina.gob.ar/sinagir/plan-familiar-de-emergencias).
- [Cruz Roja Argentina: botiquín](https://www.cruzroja.org.ar/blog/que-es-y-que-debe-llevar-un-botiquin-de-primeros-auxilios) y [DINESA: botiquín](https://www.argentina.gob.ar/salud/dinesa/recomendaciones/botiquin).
- [American Red Cross: kit de supervivencia](https://www.redcross.org/get-help/how-to-prepare-for-emergencies/survival-kit-supplies.html) y [botiquín para cuatro](https://www.redcross.org/get-help/how-to-prepare-for-emergencies/anatomy-of-a-first-aid-kit.html).
- [CDC: reserva de agua](https://www.cdc.gov/water-emergency/es/about/how-to-create-and-store-an-emergency-water-supply.html) y [ANMAT: agua y alimentos](https://www.argentina.gob.ar/node/109069).
- [University of Georgia: alimentos de emergencia](https://www.fcs.uga.edu/extension/preparing-an-emergency-food-supply-short-term-food-storage) (si la ruta no está disponible, localizar la guía original por título) y [FoodSafety.gov](https://www.foodsafety.gov/keep-food-safe/food-safety-in-disaster-or-emergency).
- [Gobierno de Canadá: lista de emergencia](https://www.canada.ca/en/services/policing/emergencies/preparedness/get-prepared/emergency-kits/get-kit.html), [National Park Service: Ten Essentials](https://www.nps.gov/articles/10essentials.htm) y [Cruz Roja australiana: Get Packing](https://www.redcross.org.au/emergencies/prepare/packing/).

La investigación anterior distinguió salida de un día según SINAGIR, tres días y dos semanas según otras guías, y usó 4 L/persona/día como redondeo de una referencia de un galón estadounidense. No convertir estas cifras en una regla médica universal. No se encontró una guía pública verificable del Ejército Argentino orientada a familias que aportara a aquella selección. Si se amplía la investigación, registrar resultados sin atribuir recomendaciones no verificadas.

## 7. Hoja de ruta propuesta

| Fase | Resultado esperado | Criterio de cierre |
|---|---|---|
| 0. Organización | Estructura, fuentes, backlog, asistentes evaluados y guía de incorporación. | Alcance y dependencias revisados. |
| 1. Prototipo de datos | Catálogo central, reglas y planilla universal. | Casos familiares distintos y trazabilidad verificados. |
| 2. MVP móvil offline | Perfil, inventario, sugerencias de kit, botiquín y plan familiar. | Las funciones esenciales operan en modo avión y recuperan datos. |
| 3. Integración regional | Clima, alertas, caché y exportaciones. | Fuentes y vigencia verificables; fallas de red bien representadas. |
| 4. Revisión y difusión | Accesibilidad, privacidad, licencias, manuales, distribución. | Validaciones humanas y técnicas, autorización de lanzamiento y publicación. |

Las fases se ejecutarán una vez autorizado el desarrollo. No existe compromiso de fechas, presupuesto, plataforma, proveedor o tecnología. Codex deberá estimar esas variables y proponer alternativas antes de comprometerlas.

## 8. Pendientes y límites de la definición

- Validar nombre e identidad de la iniciativa, público objetivo y alcance geográfico inicial.
- Elegir plataforma móvil y estrategia de distribución; Android primero es una alternativa a evaluar, no una decisión aprobada.
- Definir las reglas de cantidades del catálogo, política de fuentes, actualización y revisión profesional.
- Determinar fuentes de clima y alertas, disponibilidad de acceso y permisos de reutilización.
- Resolver privacidad de perfiles, exportación, backups, geolocalización y sincronización opcional.
- Determinar licencias y alcance de publicación, responsabilidades de mantenimiento y sostenibilidad.
- Acordar criterios de revisión humana, seguridad y lanzamiento. Ninguna IA ni aplicación debe ser presentado como sustituto de un servicio oficial de emergencia.

**Fin del documento inicial.** Mantenerlo como referencia de producto y trasladar las decisiones confirmadas, propuestas y pendientes a los documentos de trabajo a medida que avance el proyecto.
