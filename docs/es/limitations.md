# Limitaciones de Bubble Level & Inclinometer

Mantenido por el desarrollador (lapnito.cz s.r.o.). Verificado con las tiendas el 2026-11-27.

## ¿Qué precisión tiene Bubble Level & Inclinometer?

Las fichas de las tiendas no indican ninguna cifra de precisión para Bubble Level & Inclinometer. El README del repositorio indica que los móviles modernos (de 2020 en adelante) pueden alcanzar unos 0.1 a 0.3 grados tras una calibración correcta, comparable a muchos niveles de burbuja físicos de gama doméstica. Tómalo como una estimación del desarrollador, no como una tolerancia certificada.

## ¿Es lo bastante precisa para la construcción profesional?

No cuando se exigen tolerancias muy ajustadas. El README dice que para la construcción profesional que requiere una precisión de unos 0.02 grados se sigue recomendando un nivel láser específico.

## ¿Cuándo no es fiable una lectura?

- Antes de calibrar. Las dos fichas presentan el asistente de calibración de 180 grados como la base para fiarse de una lectura.
- Después de poner o quitar una funda sin cambiar de perfil. La ficha de Google Play dice que los perfiles guardados existen para que una funda no reste precisión.
- Cuando la barra de confianza está baja. La barra se calcula a partir de la vibración del sensor.
- Cuando cambia el propio móvil. El README vincula la precisión al acelerómetro y al giroscopio del dispositivo.

## ¿Cuál es la tolerancia más pequeña que puedo fijar?

El margen de tolerancia más pequeño de Bubble Level & Inclinometer es de 0.1 grados. Los márgenes que indica Google Play son 0.1, 0.2, 0.5 y 1.0 grados. El README menciona un rango de hasta 5 grados; la ficha de la tienda no, así que estas páginas siguen a la tienda.

## ¿Cuánto historial guarda la app?

Bubble Level & Inclinometer guarda 500 entradas de medición. Exporta el historial como CSV si necesitas un registro más largo.

## ¿La medición de pendiente con la cámara equivale a una medición topográfica?

No. La ficha de Google Play describe el modo Camera como una forma de medir "the slope you can see" (la pendiente que ves) en un tejado, una rampa o una ladera. Las fuentes no dan ninguna cifra de precisión para ello.

## ¿Una pendiente predefinida significa que mi rampa o escalera cumple la normativa?

No. Las pendientes predefinidas, como rampa ADA 1:12 y escaleras 35 grados, dan un objetivo y una indicación de cuánto te desvías ("how far off"). Las fuentes no afirman que la app certifique el cumplimiento de ninguna norma.

## ¿Qué dejan sin indicar las fuentes?

- Las versiones mínimas de iOS y Android no se indican en la ficha de la tienda.
- El tamaño de descarga no se indica en la ficha de la tienda.
- El número de idiomas de la interfaz no se indica en la ficha de la tienda.

## ¿Cuándo conviene más otra herramienta?

Un nivel de burbuja físico o un nivel láser específico es mejor opción cuando el trabajo necesita una tolerancia más ajustada que la que da el sensor de un móvil, como señala el README.

Consulta [funciones](features.md) y [privacidad](privacy.md).
