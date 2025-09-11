# Gtk Flatpak Demo

App ID: `com.example.GtkDemo` • Runtime: **GNOME 48**

---

## Requirements

* **Flatpak** and **flatpak-builder**
* **GNOME Platform & SDK 48** from Flathub

```bash
flatpak --user remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak --user install -y flathub org.gnome.Platform//48 org.gnome.Sdk//48
```

---

## Build & run (locally)

```bash
flatpak-builder --user --force-clean --install build-dir org.flatkpak.demo.yml

# Run app
flatpak run com.example.GtkDemo
```

---

## Create a distributable bundle

```bash
flatpak-builder --force-clean --repo=repo build-dir org.flatkpak.demo.yml
flatpak build-bundle repo GtkDemo.flatpak com.example.GtkDemo \
  --runtime-repo=https://dl.flathub.org/repo/flathub.flatpakrepo
```

can install it with:

```bash
flatpak install GtkDemo.flatpak
flatpak run com.example.GtkDemo
```

---

## CI/CD pipeline

uses github actions to install requirements, build flatpak and then uploads as an artifact to be used