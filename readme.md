# Tutorial 8 - Game Feel & Balancing

## Opini Game Feel
Menurut saya, penambahan fitur akselerasi dan deselerasi melalui penggunaan interpolasi (`lerp`) membuat pergerakan karakter terasa jauh lebih responsif, natural, dan berbobot. Hal ini memberikan kontrol yang lebih memuaskan bagi pemain karena pergerakan tidak lagi terasa kaku (instan ke kecepatan penuh atau langsung berhenti). Selain itu, dengan ditambahkannya efek *particle trail* menggunakan `GPUParticles2D` ketika pemain berlari dengan kecepatan penuh, terdapat umpan balik (feedback) visual yang kuat. Efek partikel ini berhasil mengkomunikasikan *state* kecepatan karakter dengan jelas dan secara signifikan meningkatkan *Game Feel*, membuat pengalaman bermain terasa lebih dinamis, hidup, dan memuaskan secara visual.

## Penjelasan Game Balancing
Untuk mencapai *state "Flow"*, saya mengatur **Spawn Rate** pada *Enemy Spawner* menjadi **3.5 detik**. Alasan pemilihan nilai ini adalah:
- Jika *Spawn Rate* diatur pada *default* atau terlalu rendah (misalnya 0.3 detik seperti awal), musuh akan muncul terlalu sering sehingga menciptakan tembok halangan yang tidak bisa dilewati pemain, yang mana hanya akan menyebabkan *Rage Quit* karena levelnya terlalu sulit atau mustahil diselesaikan.
- Sebaliknya, jika *Spawn Rate* diatur menjadi 5 detik, rentang antar musuh terasa terlalu longgar, membuat tantangan menjadi terlalu mudah, minim resiko, dan menyebabkan pemain merasa bosan.
- Dengan nilai **3.5 detik**, musuh memberikan jeda waktu yang pas bagi pemain untuk melompat menghindari bahaya dengan *timing* yang cukup, tetapi tetap mempertahankan tekanan agar pemain harus terus bergerak waspada, menciptakan keadaan *Flow* yang ideal dan seimbang.
