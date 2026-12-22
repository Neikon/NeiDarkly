# NeiDarkly

Esquema de colores oscuro y translúcido para KDE Plasma 6, basado en Darkly y Darkly Glass. La barra de título y los paneles laterales dejan ver más el fondo, mientras que las vistas y los controles ganan opacidad. Las selecciones tienen un fondo verde petróleo opaco y texto claro.

## Instalar los colores

Importa [NeiDarkly.colors](schemes/NeiDarkly.colors) desde **Preferencias del sistema → Colores y temas → Colores → Instalar desde archivo** y aplícalo. Puedes instalar también [NeiDarkly (Dolphin)](schemes/NeiDarklyDolphin.colors) y elegirlo en el menú **Preferencias → Esquema de color de la ventana** de Dolphin. La variante suaviza la cabecera de columnas y disimula la línea entre Lugares y la vista de archivos.

Para reproducir el efecto, usa el estilo de aplicaciones y la decoración de ventanas de [Darkly](https://github.com/Bali10050/Darkly). La transparencia efectiva depende de cómo pinta sus fondos cada aplicación.

## Ajustes opcionales de Darkly

El [perfil darklyrc](presets/darklyrc) iguala el fondo de Lugares y la barra de herramientas de Dolphin al 44 % de opacidad, deja la vista de archivos al 58 % y desactiva varios marcos y separadores decorativos. Estos ajustes son globales para Darkly. Guarda una copia de tu `darklyrc` antes de sustituirlo.

```bash
config_dir="${XDG_CONFIG_HOME:-$HOME/.config}"
mkdir -p "$config_dir"
cp -i presets/darklyrc "$config_dir/darklyrc"
```

Cierra y vuelve a abrir las aplicaciones para que lean los ajustes.

## Preferencias del sistema

El [lanzador opcional](extras/neidarkly-systemsettings) evita que los módulos Qt Quick de Preferencias del sistema superpongan varios fondos al usar NeiDarkly. En **Tema global**, la barra de título y el lateral quedan al 44 %, y el contenido y la barra inferior al 70 %. El lanzador genera los ajustes en un directorio temporal a partir de los módulos QML instalados.

Con NeiDarkly aplicado, cierra Preferencias del sistema y ejecuta desde el repositorio:

```bash
./extras/neidarkly-systemsettings kcm_lookandfeel
```

Para usarlo desde el menú de Plasma, puedes instalar el lanzador y una copia local de la entrada de escritorio. El ejemplo usa la ruta de Fedora y Bazzite para la entrada original. Si ya tienes una entrada local, guarda una copia antes de reemplazarla.

```bash
applications_dir="${XDG_DATA_HOME:-$HOME/.local/share}/applications"
mkdir -p "$HOME/.local/bin" "$applications_dir"
install -m 755 extras/neidarkly-systemsettings "$HOME/.local/bin/neidarkly-systemsettings"
sed "s|^Exec=systemsettings|Exec=$HOME/.local/bin/neidarkly-systemsettings|" \
    /usr/share/applications/systemsettings.desktop > "$applications_dir/systemsettings.desktop"
kbuildsycoca6
```

Probado en Bazzite con Plasma 6.8.4 y Darkly 0.6.1. La comprobación visual del lanzador cubrió **Tema global**. Si la estructura de los módulos QML cambia, el lanzador abre Preferencias del sistema normalmente.

## Créditos

Los esquemas derivan de [Darkly](https://github.com/Bali10050/Darkly) y de la variante Darkly Glass. La jerarquía de transparencia se inspira en [el estilo de GitHub de Neikon](https://github.com/Neikon/my-internet/blob/main/websites/github.com.css). El proyecto se distribuye bajo GPL-2.0-or-later. Consulta [COPYING](COPYING).
