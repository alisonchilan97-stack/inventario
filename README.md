# inventario
import os


class Producto:
    """Representa un producto individual en el inventario."""

    def __init__(self, id_prod, nombre, cantidad, precio):
        self.id_prod = id_prod
        self.nombre = nombre
        self.cantidad = cantidad
        self.precio = precio

    def __str__(self):
        # Formato CSV simple para el archivo de texto
        return f"{self.id_prod},{self.nombre},{self.cantidad},{self.precio}"


class Inventario:
    """Gestiona la colección de productos y la persistencia en archivos."""

    def __init__(self, archivo="inventario.txt"):
        self.archivo = archivo
        self.productos = {}
        self.cargar_desde_archivo()

    def cargar_desde_archivo(self):
        """Lee el archivo al iniciar y reconstruye el diccionario en memoria."""
        if not os.path.exists(self.archivo):
            print(f"--- Aviso: El archivo '{self.archivo}' no existe. Se creará uno nuevo. ---")
            return

        try:
            with open(self.archivo, 'r', encoding='utf-8') as f:
                for linea in f:
                    linea = linea.strip()
                    if not linea: continue  # Saltar líneas vacías

                    partes = linea.split(',')
                    if len(partes) == 4:
                        id_p, nom, cant, prec = partes
                        self.productos[id_p] = Producto(id_p, nom, int(cant), float(prec))
            print(">>> Inventario cargado exitosamente desde el disco.")
        except FileNotFoundError:
            print("Error: El archivo desapareció durante la lectura.")
        except PermissionError:
            print("Error: No tienes permisos para leer el archivo de inventario.")
        except ValueError:
            print("Error: El archivo contiene datos con formato inválido o corrupto.")
        except Exception as e:
            print(f"Error inesperado al cargar: {e}")

    def guardar_en_archivo(self):
        """Escribe todos los productos actuales en el archivo de texto."""
        try:
            with open(self.archivo, 'w', encoding='utf-8') as f:
                for p in self.productos.values():
                    f.write(f"{p}\n")
        except PermissionError:
            print("Error: Permiso denegado al intentar escribir en el archivo.")
        except Exception as e:
            print(f"Error crítico al guardar datos: {e}")

    def agregar(self, id_p, nombre, cantidad, precio):
        if id_p in self.productos:
            print(f"⚠ El ID '{id_p}' ya existe. Use la opción de actualizar.")
        else:
            nuevo = Producto(id_p, nombre, cantidad, precio)
            self.productos[id_p] = nuevo
            self.guardar_en_archivo()
            print(f"✓ '{nombre}' guardado correctamente.")

    def actualizar(self, id_p, nueva_cant):
        if id_p in self.productos:
            self.productos[id_p].cantidad = nueva_cant
            self.guardar_en_archivo()
            print(f"✓ Stock de ID {id_p} actualizado en el archivo.")
        else:
            print("⚠ Error: Producto no encontrado.")

    def eliminar(self, id_p):
        if id_p in self.productos:
            del self.productos[id_p]
            self.guardar_en_archivo()
            print(f"✓ Producto {id_p} eliminado del registro físico.")
        else:
            print("⚠ Error: No existe un producto con ese ID.")

    def mostrar_todo(self):
        if not self.productos:
            print("\n[ Inventario Vacío ]")
        else:
            print("\n--- ESTADO ACTUAL DEL INVENTARIO ---")
            for p in self.productos.values():
                print(f"ID: {p.id_prod:5} | Nombre: {p.nombre:15} | Stock: {p.cantidad:5} | Precio: ${p.precio:8.2f}")


def ejecutar_interfaz():
    sistema = Inventario()

    while True:
        print("\n========================================")
        print("   SISTEMA DE GESTIÓN DE INVENTARIOS   ")
        print("========================================")
        print("1. Agregar producto")
        print("2. Actualizar cantidad")
        print("3. Eliminar producto")
        print("4. Ver inventario completo")
        print("5. Salir")

        opcion = input("\nSeleccione una opción: ")

        try:
            if opcion == "1":
                id_p = input("ID único: ")
                nom = input("Nombre del producto: ")
                cant = int(input("Cantidad inicial: "))
                prec = float(input("Precio unitario: "))
                sistema.agregar(id_p, nom, cant, prec)

            elif opcion == "2":
                id_p = input("Ingrese el ID del producto: ")
                nueva_cant = int(input("Ingrese la nueva cantidad: "))
                sistema.actualizar(id_p, nueva_cant)

            elif opcion == "3":
                id_p = input("Ingrese el ID a eliminar: ")
                sistema.eliminar(id_p)

            elif opcion == "4":
                sistema.mostrar_todo()

            elif opcion == "5":
                print("Cerrando sistema. ¡Hasta pronto!")
                break
            else:
                print("Opción no válida. Intente del 1 al 5.")

        except ValueError:
            print("⚠ Error: Entrada inválida. Cantidad debe ser entero y Precio debe ser decimal.")
        except Exception as e:
            print(f"⚠ Ocurrió un error inesperado: {e}")


if __name__ == "__main__":
    ejecutar_interfaz()
