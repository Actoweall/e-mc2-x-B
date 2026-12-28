Этот проект — симулятор всей вселенной и плевок в лицо современной коммерческой индустрии с её подписками на воздух, 200-гигабайтными патчами и движками на костылях.

Игра создана с бюджетом размером с крошки с барского стола, в режиме строгой секретности из-под полы — силами одного выскочки против корпоративных комбайнов за миллиарды долларов. Это официальное объявление крестового похода против раздутого софта, закрытых экосистем, CAD-редакторов и операционных систем.

Единственная зависимость проекта — стандартная библиотека Rust 2024 (std), которая поставляется с навязчивостью государственных налогов, и наличие у вас процессора (не факт, что в следующем коммите не появится кодек для печати этой игры на 3D-принтере через VGA-порт на шестерёнках).


<img width="767" height="745" alt="изображение" src="https://github.com/user-attachments/assets/fcc4b746-1417-43de-b75d-df958015714d" />
<img width="1280" height="695" alt="изображение" src="https://github.com/user-attachments/assets/d0061cc8-e4a3-4a50-856c-b0d426fb7afe" />



Сборка в Андройде при входе в папку через консоль Termux


sed -i 's/any(windows, target_os = "linux", target_os = "android")/any(windows, target_os = "linux")/' main.rs &&
pkg install -y aapt aapt2 apksigner zip openjdk-17 &&
termux-wake-lock &&
TARGET_CPU=native bash tools/build_android.sh &&
termux-wake-unlock


Сборка на Линукс


flatpak run --filesystem=home --command=sh org.freedesktop.Sdk//24.08 -c "$(which rustc) --edition 2024 -O main.rs -o Reality"
export PATH="$HOME/.cargo/bin:$PATH"; flatpak run --filesystem=home --command=sh org.freedesktop.Sdk//24.08 -c "$(which rustc) --edition 2024 -O main.rs -o Reality"
