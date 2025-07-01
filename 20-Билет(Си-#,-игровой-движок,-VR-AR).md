## 1. Интегрированная среда разработки (IDE) и компиляторы

Visual Studio Code (с плагинами для C#/C++ и Unity/Unreal)
`sudo apt install code  # Debian/Ubuntu`

Установка .NET (для C#)

`sudo apt install -y dotnet-sdk-8.0`

GCC / Clang (для C++)
`sudo apt install build-essential clang`

## 2. Игровые движки

Godot Engine (нативный под Linux, поддерживает C# и C++)

`sudo apt install godot3`

_**2.1 Настройка VR-режима в Godot**_
Godot + OpenXR
Установите OpenXR Plugin в Godot.

Настройте проект на использование OpenXR.

Unreal Engine (требует компиляции из исходников)

`git clone --depth 1 https://github.com/EpicGames/UnrealEngine.git`
`cd UnrealEngine`
`./Setup.sh && ./GenerateProjectFiles.sh && make`

## 3. SDK для AR/VR устройств
SteamVR (для HTC Vive, Valve Index)

1. Включите репозиторий multiverse (для Ubuntu):

`sudo add-apt-repository multiverse`

`sudo apt update`

`wget https://steamcdn-a.akamaihd.net/client/installer/steam.deb`
`sudo dpkg -i steam.deb`
`sudo apt --fix-broken install`

OpenXR (для совместимости VR)

`sudo apt install libopenxr-dev`

Запустите Steam, установите SteamVR через библиотеку.

ALVR (для Oculus Quest через Wi-Fi)

`sudo apt install -y flatpak`

`flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`

`flatpak install flathub org.alvr.ALVR`

## 4. Инструменты для 3D-графики

`sudo apt install -y blender`


## 5. Безопасность данных

Firewall (UFW)

`sudo apt install ufw`

`sudo ufw enable`

## 6. Обновление системы и установка зависимостей

`sudo apt update && sudo apt upgrade -y`

`sudo apt install -y git cmake build-essential libgl1-mesa-dev libx11-dev vulkan-tools libvulkan-dev libssl-dev`

## 7. Установка последних версий игровых движков

`sudo apt install godot3`

## 8. Установка SDK для AR/VR устройств

SteamVR (HTC Vive, Valve Index)

`sudo apt install steam`

## 9. Драйверы для видеокарт и VR

Драйверы USB для VR-шлемов

`sudo apt install udev libusb-1.0-0-dev`