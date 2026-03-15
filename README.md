# Name
import tkinter as tk
from tkinter import messagebox

# --- Simple Data Storage ---
# In a real-world app, this would use a database like SQLite or Firebase.
passwords_db = {}

def save_password():
    ssid = ssid_entry.get()
    pwd = pwd_entry.get()
    if ssid and pwd:
        passwords_db[ssid] = pwd
        update_list()
        ssid_entry.delete(0, tk.END)
        pwd_entry.delete(0, tk.END)
        messagebox.showinfo("Success", f"Stored password for: {ssid}")
    else:
        messagebox.showwarning("Error", "Please enter both Network Name and Password.")

def update_list():
    listbox.delete(0, tk.END)
    for ssid in passwords_db:
        listbox.insert(tk.END, f"Network: {ssid}")

def show_password(event):
    selection = listbox.curselection()
    if selection:
        # Extract name and fetch password from our local tracker
        ssid = listbox.get(selection[0]).replace("Network: ", "")
        pwd = passwords_db.get(ssid)
        messagebox.showinfo("WiFi Tracker", f"SSID: {ssid}\nPassword: {pwd}")

# --- UI Setup ---
root = tk.Tk()
root.title("WiFi Tracker & Unlimited Manager")
root.geometry("400x550")

# Header
tk.Label(root, text="WiFi Network Tracker", font=("Arial", 16, "bold")).pack(pady=10)

# Input Fields
tk.Label(root, text="Network Name (SSID):", font=("Arial", 10)).pack()
ssid_entry = tk.Entry(root, width=35)
ssid_entry.pack(pady=5)

tk.Label(root, text="Password:", font=("Arial", 10)).pack()
pwd_entry = tk.Entry(root, width=35, show="*")
pwd_entry.pack(pady=5)

# Action Button
save_btn = tk.Button(root, text="Track & Save Network", command=save_password, 
                     bg="#2196F3", fg="white", font=("Arial", 10, "bold"), padx=10)
save_btn.pack(pady=20)

# Tracker List display
tk.Label(root, text="Managed Networks (Double-click to view):", font=("Arial", 10, "italic")).pack()
listbox = tk.Listbox(root, width=45, height=15)
listbox.pack(pady=10)
listbox.bind('<Double-1>', show_password)

# Footer
tk.Label(root, text="Note: For personal network management only.", fg="gray", font=("Arial", 8)).pack(side="bottom", pady=5)

root.mainloop()
