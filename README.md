from PIL import Image
import pytesseract

# Si estás en Windows, indica la ruta de Tesseract
# pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'

# Carga la imagen
imagen = Image.open("ejemplo.png")

# Extrae texto de la imagen
texto = pytesseract.image_to_string(imagen)

print("Texto detectado:")
print(texto)
