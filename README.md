# organizador_de_archivo
Codigo para Orgazisar archivos por tipos
import os
import shutil
import sys
from pathlib import Path

TIPOS_ARCHIVOS = {
    "Imágenes": [".jpg", ".jpeg", ".png", ".gif", ".svg", ".bmp"],
    "Documentos": [".pdf", ".docx", ".doc", ".txt", ".xlsx", ".xls", ".ppt", ".pptx"],
    "Videos": [".mp4", ".avi", ".mkv", ".mov", ".flv"],
    "Música": [".mp3", ".wav", ".flac", ".ogg"],
    "Comprimidos": [".zip", ".rar", ".7z", ".tar", ".gz"],
    "Códigos": [".py", ".js", ".html", ".css", ".java", ".cpp"]
}

def mover_archivo(ruta_origen, ruta_destino):
    try:
        shutil.move(ruta_origen, ruta_destino)
    except PermissionError:
        print(f"No se pudo mover {ruta_origen.name}: Permisos insuficientes")
    except Exception as e:
        print(f"Error al mover {ruta_origen.name}: {str(e)}")

def organizar_archivos(carpeta):
    carpeta = Path(carpeta)
    for carpeta_destino in TIPOS_ARCHIVOS.keys():
        ruta_carpeta = carpeta / carpeta_destino
        ruta_carpeta.mkdir(exist_ok=True)

    for archivo in carpeta.iterdir():
        if archivo.is_file():
            extension = archivo.suffix.lower()
            movido = False
            for carpeta_destino, extensiones in TIPOS_ARCHIVOS.items():
                if extension in extensiones:
                    ruta_destino = carpeta / carpeta_destino / archivo.name
                    contador = 1
                    while ruta_destino.exists():
                        ruta_destino = carpeta / carpeta_destino / f"{archivo.stem}_{contador}{archivo.suffix}"
                        contador += 1
                    mover_archivo(archivo, ruta_destino)
                    movido = True
                    break
            if not movido:
                ruta_otros = carpeta / "Otros"
                ruta_otros.mkdir(exist_ok=True)
                ruta_destino_otros = ruta_otros / archivo.name
                mover_archivo(archivo, ruta_destino_otros)

if __name__ == "__main__":
    carpeta = sys.argv[1] if len(sys.argv) > 1 else "C:\\Users\\tuUsuario\\Downloads"
    if Path(carpeta).is_dir():
        organizar_archivos(carpeta)
    else:
        print(f"Error: La carpeta '{carpeta}' no existe o no es una carpeta válida")
