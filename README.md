# Zateo

Zateo es una app para chatear con amigos y familia, como WhatsApp. Con grupos, chats privados y fotos.

## Qué tiene

- Cuentas por email, sin número de teléfono
- Chats privados y grupos
- Fotos
- Lista de chats con buscador, hora y doble check

De momento no tiene llamadas, estados ni notas de voz. Eso queda para más adelante.

## Cómo entrar

1. Abre el link de la app.
2. Si es la primera vez, pulsa Crear cuenta y pon tu email y una contraseña.
3. Si ya tienes cuenta, entra con Iniciar sesión.
4. Pulsa Nuevo chat y elige a quién quieres escribir.

## Cómo publicarla

La app es una sola página, `index.html`, conectada a Supabase.

Para ponerla en internet con Vercel, gratis:

1. Sube `index.html` y `vercel.json` a un repositorio en GitHub llamado `zateo`.
2. Entra en Vercel, pulsa Add New y luego Project.
3. Importa el repositorio `zateo` y pulsa Deploy. No hay que configurar nada.
4. Vercel te dará un link del estilo `zateo.vercel.app`. Ese es el link para pasar a tu gente.

También funciona arrastrando la carpeta en Netlify Drop.

## Último paso en Supabase

Una sola vez, en Supabase, abre tu proyecto y ve a Authentication, URL Configuration:

- En Site URL pon tu link de Vercel.
- En Redirect URLs añade también ese mismo link.

Guarda. Así los correos de Supabase apuntan a tu app.

## Notas

- La clave que lleva el archivo es la clave pública de Supabase, pensada para ir en el navegador. No metas nunca la clave service_role ni la contraseña de la base de datos.
- Los mensajes nuevos aparecen solos cada pocos segundos.
