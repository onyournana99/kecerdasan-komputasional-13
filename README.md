### 1. Apa yang dimaksud dengan State, Action, dan Reward dalam Reinforcement Learning?###
       a. state: kondisi atau posisi lingkungan yang sedang diamati oleh agent. (pada FrozenLake, state adalah posisi agent pada setiap kotak di peta)
       b. action: tindakan yang dapat dilakukan agent untuk berpindah dari satu state ke state lain. (Pada FrozenLake terdapat 4 aksi: kiri, kanan, atas, dan bawah)
       c. reward:adalah nilai umpan balik yang diberikan lingkungan setelah agent melakukan suatu aksi 
       -jika agent mencapai goal, reward = 1.
       -jika belum mencapai goal atau gagal, reward = 0.
       
### 2. Apa fungsi dari Learning Rate (α)?
       a. learning rate: mengatur seberapa besar informasi baru memengaruhi nilai Q yang sudah ada.
           <img width="74" height="20" alt="image" src="https://github.com/user-attachments/assets/58a299f5-31f9-4492-8358-26b674a6f7e0" />
          artinya agent memberikan bobot yang cukup besar (80%) pada pengalaman baru saat memperbarui Q-Table.
        -nilai α besar → belajar lebih cepat tetapi bisa kurang stabil.
        -nilai α kecil → belajar lebih lambat tetapi lebih stabil.
        
### 3. Apa fungsi dari Discount Factor (γ)?
        yaitu menentukan seberapa penting reward masa depan dibanding reward saat ini <img width="74" height="17" alt="image" src="https://github.com/user-attachments/assets/ca4e19c6-dbda-45cf-8b6a-186b8624916d" />
        artinya agent masih sangat mempertimbangkan reward yang akan diperoleh kedepannya (95%).
        -γ mendekati 1 → agent berpikir jangka panjang.
        -γ mendekati 0 → agent hanya fokus pada reward langsung.
        
### 4. Mengapa digunakan metode Exploration dan Exploitation?
       menggunkan metode ini karena agar agent dapat belajar secara efektif.
       exploration : Agent mencoba aksi secara acak untuk mencari pengalaman baru. <img width="184" height="24" alt="image" src="https://github.com/user-attachments/assets/82dd0205-d390-4728-8df2-00b4cf71f5cc" /> 
       dengan tujuan menemukan jalur atau strategi yang mungkin lebih baik dan menghindari terjebak pada solusi yang belum tentu optimal.
       exploitation: gent memilih aksi terbaik berdasarkan Q-Table <img width="410" height="152" alt="image" src="https://github.com/user-attachments/assets/c62466e5-191c-4b50-8dad-2ce02a975823" />
        dengan tujuan memanfaatkan pengetahuan yang sudah dipelajari dan memaksimalkan reward. keduanya harus seimbang agar agent dapat belajar sekaligus memperoleh hasil terbaik.
        
### 5. Bagaimana perubahan nilai reward setelah training 2000 episode?
Setelah training selama 2000 episode, nilai reward umumnya akan meningkat dan menjadi lebih stabil. 
terjadi karena -Agent semakin sering menemukan jalur menuju goal
                -Nilai pada Q-Table semakin akurat
                -Nilai epsilon terus menurun sehingga agent lebih banyak melakukan exploitation daripada exploration
setelah 2000 episode, performa agent menjadi lebih baik, reward rata-rata meningkat, dan agent mampu mencapai goal dengan lebih konsisten.

## Tugas Lanjutan
Modifikasi program sehingga:
Menggunakan environment Taxi-v3 Menampilkan rata-rata reward setiap 100 episode Membandingkan hasil training 1000, 2000, dan 5000 episode
1000 episode
<img width="559" height="1078" alt="image" src="https://github.com/user-attachments/assets/3ef5dabb-65d1-4ea5-9ef0-156056e2b250" />
<img width="218" height="262" alt="image" src="https://github.com/user-attachments/assets/e473e750-2a4b-4ec5-a4d3-5c60f51b7817" />
<img width="370" height="151" alt="image" src="https://github.com/user-attachments/assets/854f8ce8-1f16-4268-bd75-48c4caad4bf6" />

2000 episode
<img width="625" height="1077" alt="image" src="https://github.com/user-attachments/assets/eaa238bd-abad-4337-884f-62ca1c340790" />
<img width="296" height="319" alt="image" src="https://github.com/user-attachments/assets/dac6e8e0-fb41-47fa-9411-fc8d1a991704" />
<img width="301" height="158" alt="image" src="https://github.com/user-attachments/assets/3b1661bd-9de8-4335-8705-4a5a527c404d" />

5000
<img width="559" height="1078" alt="image" src="https://github.com/user-attachments/assets/297ee167-c3df-4c71-b5f7-2b5a7da46ad6" />
<img width="482" height="269" alt="image" src="https://github.com/user-attachments/assets/88c308bb-7c0d-467b-90ca-f38044468e5c" />
![Uploading image.png…]() 

Semakin banyak jumlah episode training, semakin baik performa agent dalam mempelajari lingkungan FrozenLake. Pada 1000 episode, agent masih belajar dan hasilnya belum stabil. Pada 2000 episode, 
agent lebih sering mencapai goal dan reward menjadi lebih konsisten. Pada 5000 episode, agent menunjukkan
performa terbaik dengan reward yang lebih stabil dan tingkat keberhasilan yang lebih tinggi. Oleh karena itu, 5000 episode memberikan hasil paling optimal dibandingkan 1000 dan 2000 episode.


