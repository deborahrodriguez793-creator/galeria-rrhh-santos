Galería de Irregularidades RRHH - Santos Carias
Una galería web moderna para gestionar y visualizar imágenes de irregularidades de recursos humanos.
🌟 Características

Drag & Drop: Arrastra y suelta imágenes directamente
Compresión automática: Las imágenes grandes se optimizan automáticamente
Almacenamiento local: Las imágenes se guardan en el navegador
Lightbox avanzado: Visualización ampliada con zoom y navegación
Responsive: Se adapta a cualquier dispositivo
Validación: Solo acepta formatos de imagen válidos (JPG, PNG, GIF, WebP)

🚀 Demo en vivo
Puedes ver la aplicación funcionando aquí: Ver Demo
📋 Instalación

Clona este repositorio:

bashgit clone https://github.com/tu-usuario/galeria-rrhh-santos.git

Navega al directorio:

bashcd galeria-rrhh-santos

Abre index.html en tu navegador web.

🎯 Uso

Subir imágenes:

Arrastra archivos desde tu computadora al área de subida
O haz clic en el área para seleccionar archivos


Ver imágenes:

Haz clic en cualquier miniatura para ver la imagen ampliada
Usa las flechas o el teclado para navegar
Rueda del mouse para hacer zoom


Gestionar imágenes:

Botón X en cada imagen para eliminar individualmente
Botón "Limpiar galería" para eliminar todas



🛠️ Tecnologías utilizadas

HTML5: Estructura semántica
CSS3: Diseño moderno con gradientes y animaciones
JavaScript ES6+: Funcionalidad interactiva
LocalStorage: Persistencia de datos
FileReader API: Procesamiento de imágenes
Canvas API: Compresión de imágenes

⚙️ Configuración
Límites de archivo

Tamaño máximo por imagen: 5MB
Formatos soportados: JPG, JPEG, PNG, GIF, WebP
Compresión automática: Las imágenes se redimensionan a máximo 1920px

Personalización
Puedes modificar las siguientes variables en el código:
javascriptconst MAX_FILE_SIZE = 5 * 1024 * 1024; // 5MB
const MAX_STORAGE_SIZE = 4 * 1024 * 1024; // 4MB
const SUPPORTED_FORMATS = ['image/jpeg', 'image/jpg', 'image/png', 'image/gif', 'image/webp'];
🎨 Personalización de estilos
Los colores principales se definen en variables CSS:
css:root {
  --primary: #F92B21;    /* Color principal */
  --secondary: #ff6b6b;  /* Color secundario */
  --bg: linear-gradient(135deg, #fdfbfb, #ebedee); /* Fondo */
  --text: #333;          /* Color de texto */
}
📁 Estructura del proyecto
galeria-rrhh-santos/
├── index.html              # Archivo principal
├── LogoDoriplast2025_BLANCO.png  # Logo de la empresa
├── README.md              # Este archivo
├── .gitignore            # Archivos a ignorar por Git
└── assets/               # Recursos adicionales (opcional)
🔧 Requisitos

Navegador web moderno con soporte para:

JavaScript ES6+
LocalStorage
FileReader API
Canvas API



🤝 Contribuir

Fork el proyecto
Crea una rama para tu feature (git checkout -b feature/nueva-funcionalidad)
Commit tus cambios (git commit -am 'Agrega nueva funcionalidad')
Push a la rama (git push origin feature/nueva-funcionalidad)
Abre un Pull Request

📝 Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE para detalles.
👨‍💻 Autor
Tu Nombre

GitHub: @Déborah31111
Email: deborahajanel9@gmail.com
🙏 Agradecimientos

Diseño inspirado en interfaces modernas de gestión
Iconografía de emojis para mejor UX
Optimizado para el flujo de trabajo de RRHH


Nota: Esta aplicación almacena las imágenes localmente en tu navegador. Para un uso en producción, considera implementar un backend para almacenamiento permanente.