#  El Vivero

Control de riego de plantas compartido entre varias personas (funciona igual en cualquier OS, es solo una web). Cada planta muestra un anillo que se rellena según pasan los días desde el último riego, con reglas de riego personalizables por planta.


## Funcionalidades

- Acceso restringido por login (email/contraseña) a las cuentas autorizadas
- Añadir, editar y eliminar plantas con nombre, especie e intervalo de riego
- Estado visual (al día / casi toca / atrasada) calculado automáticamente
- Sincronización en tiempo real entre dispositivos vía Firestore
- Recordatorios recurrentes al calendario del móvil (Google Calendar) con la frecuencia de riego de cada planta

## Stack

- HTML/CSS/JS puro, sin build step
- [Firebase Firestore] como base de datos en tiempo real (capa gratuita)
- Desplegado con GitHub Pages
