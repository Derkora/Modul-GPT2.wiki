# Cara Kerja GPT
## Pengertian GPT
Generative Pre-trained Transformers, yang umumnya dikenal sebagai GPT, adalah keluarga model jaringan neural yang menggunakan arsitektur transformator dan merupakan sebuah kemajuan penting dalam kecerdasan buatan (AI) yang mendukung aplikasi AI generatif seperti ChatGPT. Model GPT memberi aplikasi kemampuan untuk membuat teks dan konten yang menyerupai buatan manusia (gambar, musik, dan lainnya), serta menjawab pertanyaan dalam percakapan. Organisasi di seluruh industri menggunakan model GPT dan AI generatif untuk bot Tanya Jawab, ringkasan teks, pembuatan konten, dan pencarian.

Secara lebih spesifik, model GPT adalah model prediksi bahasa berbasis jaringan neural yang dibangun pada arsitektur Transformator. Mereka menganalisis kueri bahasa alami, yang dikenal sebagai prompt, dan memprediksi respons terbaik berdasarkan pemahaman mereka atas bahasa. Untuk melakukannya, model GPT mengandalkan pengetahuan yang mereka peroleh setelah dilatih dengan ratusan miliar parameter pada set data bahasa masif. Model GPT dapat mempertimbangkan konteks input dan secara dinamis memperhatikan berbagai bagian input sehingga mereka mampu menghasilkan respons yang panjang, bukan hanya kata berikutnya secara berurutan. 

Ada berbagai tipe jaringan neural, seperti recurrent dan convolutional. Model GPT adalah jaringan neural transformator. Arsitektur jaringan neural transformator menggunakan mekanisme self-attention agar fokus pada berbagai bagian teks input pada tiap-tiap langkah pemrosesan. Model transformator menangkap lebih banyak konteks dan meningkatkan performa pada tugas pemrosesan bahasa alami (NLP).

## Mekanisme
<p align="center">
  <img src="https://i.ibb.co/XsGRGTY/attet.png"/>
</p>

Secara umum, model GPT tersebut memiliki 2 modul utama yaitu :
1. **Encoder**\
Transformator melakukan praproses input teks sebagai embedding yang merupakan representasi matematika dari sebuah kata. Ketika dienkode dalam ruang vektor, kata-kata yang terletak berdekatan diharapkan juga mempunyai makna yang lebih dekat. Embedding ini diproses melalui komponen encoder yang menangkap informasi kontekstual dari urutan input. Ketika menerima input, blok encoder jaringan transformator memisahkan kata-kata ke dalam embedding dan menetapkan bobot untuk masing-masing. Bobot adalah parameter untuk menunjukkan relevansi kata dalam sebuah kalimat. Selain itu, encoder posisi memungkinkan model GPT untuk mencegah makna ambigu ketika sebuah kata digunakan di bagian lain kalimat. Misalnya, enkode posisi memungkinkan model transformator untuk membedakan perbedaan semantik di antara kalimat-kalimat ini: 

  * Seekor anjing mengejar seekor kucing
  * Seekor kucing mengejar seekor anjing

     Jadi, encoder ini memproses kalimat input dan menghasilkan representasi vektor dengan panjang tetap, yang dikenal sebagai embedding. Representasi ini digunakan oleh modul dekoder.

2. **Decoder**\
Decoder menggunakan representasi vektor untuk memprediksi output yang diminta. Decoder ini memiliki mekanisme self-attention bawaan untuk fokus pada berbagai bagian input dan menebak output mana yang cocok. Teknik matematika yang kompleks membantu dekoder untuk memperkirakan beberapa output yang berbeda dan memprediksi output yang paling akurat. Dibandingkan dengan pendahulunya, seperti jaringan neural recurrent, transformator bersifat lebih dapat diparalelkan karena tidak memproses kata secara berurutan satu per satu, tetapi sebaliknya, memproses seluruh input sekaligus selama siklus pembelajaran. Karena hal ini dan ribuan jam yang telah dilewati oleh para rekayasawan dalam melakukan penyesuaian serta pelatihan model GPT, model dapat memberikan jawaban yang lancar untuk hampir semua input yang diberikan.

## Melatih GPT
GPT dilatih oleh para peneliti dan pengembangnya dengan pelatihan generatif sebagai kemampuan untuk melatih model bahasa dengan data yang tidak berlabel dan mencapai prediksi yang akurat. Misal kita ambil contoh GPT-3, GPT-3 dilatih dengan lebih dari 175 miliar parameter atau bobot. Rekayasawan melatihnya di lebih dari 45 terabita data dari berbagai sumber, seperti teks web, Common Crawl, buku, dan Wikipedia. Sebelum pelatihan, kualitas rata-rata set data ditingkatkan seiring perkembangan model dari versi 1 ke versi 3. 

GPT-3 dilatih dalam mode semidiawasi. Pertama, rekayasawan machine learning memberi model deep learning data pelatihan yang tidak berlabel. GPT-3 akan memahami kalimat, memecahnya, dan merekonstruksinya menjadi kalimat baru. Dalam pelatihan tanpa pengawasan, GPT-3 berusaha untuk memberikan hasil yang akurat dan realistis dengan sendirinya. Kemudian, para rekayasawan machine learning akan menyempurnakan hasilnya dalam pelatihan yang diawasi, sebuah proses yang dikenal sebagai pembelajaran penguatan dengan umpan balik manusia (RLHF). 

## Referensi
* Dokumen Asli Jurnal : https://proceedings.neurips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf
* Medium : 
  * https://medium.com/gamebrainz/a-comprehensive-overview-of-attention-is-all-you-need-21fb9dbf7124
  * https://medium.com/@sh-tsang/review-attention-is-all-you-need-transformer-96c787ecdec1
  * https://medium.com/data-science-in-your-pocket/attention-is-all-you-need-understanding-with-example-c8d074c37767
  * Dan lain-lain
* Video : 
  * https://youtu.be/TQQlZhbC5ps?si=l4O_WXtRIQ3zh69L
  * https://youtu.be/-4Oso9-9KTQ?si=7MEed4HCilHCvL4i
  * Dan lain-lain
