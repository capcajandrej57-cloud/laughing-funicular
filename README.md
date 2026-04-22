# laughing-funicular
import tkinter as tk
from tkinter import messagebox, ttk
import requests
import json
import os

# Файл для хранения избранных пользователей
FAVORITES_FILE = "favorites.json"

def load_favorites():
    """Загружает избранных пользователей из JSON-файла."""
    if os.path.exists(FAVORITES_FILE):
        with open(FAVORITES_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    return []

def save_favorites(favorites):
    """Сохраняет избранных пользователей в JSON-файл."""
    with open(FAVORITES_FILE, "w", encoding="utf-8") as f:
        json.dump(favorites, f, ensure_ascii=False, indent=4)

def search_user():
    """Выполняет поиск пользователя на GitHub."""
    username = entry.get().strip()
    if not username:
        messagebox.showerror("Ошибка", "Поле поиска не должно быть пустым!")
        return

    url = f"https://api.github.com/users/{username}"
    response = requests.get(url)

    if response.status_code == 200:
        user_data = response.json()
        display_user(user_data)
    else:
        messagebox.showerror("Ошибка", f"Пользователь '{username}' не найден!")

def display_user(user_data):
    """Отображает данные пользователя в списке."""
    tree.delete(*tree.get_children())  # Очищаем список
    tree.insert("", "end", values=(
        user_data.get("login", "N/A"),
        user_data.get("name", "N/A"),
        user_data.get("public_repos", "N/A"),
        user_data.get("followers", "N/A")
    ))

def add_to_favorites():
    """Добавляет выбранного пользователя в избранное."""
    selection = tree.selection()
    if not selection:
        messagebox.showwarning("Предупреждение", "Выберите пользователя из списка!")
        return

    user_data = tree.item(selection[0])["values"]
    favorites = load_favorites()

    # Проверяем, нет ли пользователя уже в избранном
    if any(user["login"] == user_data[0] for user in favorites):
        messagebox.showinfo("Информация", "Этот пользователь уже в избранном!")
        return

    favorites.append({
        "login": user_data[0],
        "name": user_data[1],
        "public_repos": user_data[2],
        "followers": user_data[3]
    })
    save_favorites(favorites)
    messagebox.showinfo("Успех", f"{user_data[0]} добавлен в избранное!")

# Создание GUI
root = tk.Tk()
root.title("GitHub User Finder")
root.geometry("600x400")

# Поле ввода
entry_label = tk.Label(root, text="Введите имя пользователя GitHub:")
entry_label.pack(pady=5)
entry = tk.Entry(root, width=50)
entry.pack(pady=5)

# Кнопка поиска
search_button = tk.Button(root, text="Найти", command=search_user)
search_button.pack(pady=5)

# Таблица для отображения результатов
tree = ttk.Treeview(root, columns=("Login", "Name", "Repos", "Followers"), show="headings")
tree.heading("Login", text="Логин")
tree.heading("Name", text="Имя")
tree.heading("Repos", text="Публичных репозиториев")
tree.heading("Followers", text="Подписчиков")
tree.column("Login", width=150)
tree.column("Name", width=200)
tree.column("Repos", width=100)
tree.column("Followers", width=100)
tree.pack(fill="both", expand=True, padx=10, pady=10)

# Кнопка добавления в избранное
favorite_button = tk.Button(root, text="Добавить в избранное", command=add_to_favorites)
favorite_button.pack(pady=5)

root.mainloop()
