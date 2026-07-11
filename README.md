# kaudal-site

Páginas públicas de Kaudal (soporte y privacidad, ES/EN) servidas con GitHub Pages.
HTML estático sin build; el diseño sigue los tokens «Sobres suaves» de la app
(crema `#F1ECE3`, tinta `#221E18`, teal `#26786D`, Newsreader + Instrument Sans).

| Página | ES | EN |
|---|---|---|
| Inicio | `/` | `/en/` |
| Soporte | `/soporte.html` | `/en/support.html` |
| Privacidad | `/privacidad.html` | `/en/privacy.html` |

Estas URLs se referencian desde `fastlane/metadata/` en el repo principal de Kaudal
(`support_url` y `privacy_url` de la ficha del App Store).

Desarrollo local: `python3 -m http.server` y abrir `http://localhost:8000`.
