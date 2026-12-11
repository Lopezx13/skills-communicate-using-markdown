# Aprendizaje diario.
## Planificacion matutina
- [ ] Echa un vistazo al [blog de GitHub](https://github.blog/) para buscar ideas sobre temas.
- [ ] Infórmate sobre [GitHub Pages](https://skills.github.com/#first-day-on-github).
- [ ] Convierte mi primera entrada de blog en una página web real.
## Revision
Convierte una imagen o un vídeo del modo oscuro al modo claro utilizando [ffmpeg](https://www.ffmpeg.org)
```bash
ffmpeg -i input.mp4 -vf "negate,hue=h=180,eq=contrast=1.2:saturation=1.1" output.mp4
```
