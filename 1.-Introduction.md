# Technical Design Document

---

# [Incremental Game]

# Content version history

<table>
  <tr>
   <td><strong>Time</strong>
   </td>
   <td><strong>Version</strong>
   </td>
   <td><strong>Author</strong>
   </td>
   <td><strong>Changes</strong>
   </td>
  </tr>
  <tr>
   <td>01/06/21
   </td>
   <td>1.0
   </td>
   <td>Alfian Aldy Hamdani
   </td>
   <td>Initial document
   </td>
  </tr>
  <tr>
   <td>02/06/21
   </td>
   <td>1.1
   </td>
   <td>Alfian Aldy Hamdani
   </td>
   <td>Menambahkan class diagram
<p>
Menambahkan glossary
   </td>
  </tr>
</table>

# Introduction

Incremental game merupakan game di mana player diharuskan mengumpulkan uang atau koin dalam game untuk membuka resource berikutnya. Untuk mengumpulkan uang, player harus melakukan tapping terhadap koin dalam game. Koin juga dapat dihasilkan secara otomatis jika membuka lebih banyak resource yang tersedia dan resource dari player memiliki level tinggi.



## Purpose & Objective

Incremental game ini ditujukan untuk pemain casual yang dapat dimainkan ketika orang sedang bosan. Tujuan utama dari game ini adalah mendapatkan uang sebanyak-banyaknya dari resource yang tersedia.

## Project Scope

Pada game ini akan diimplementasikan fitur-fitur sebagai berikut:

*   Unlock resource
*   Upgrade resource
*   Auto collect resource
*   Unlock resource achievement
*   Gold milestone achievement
*   Save data to Cloud and Local
*   Load data from Cloud
*   Load data from Local