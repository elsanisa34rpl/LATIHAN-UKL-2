# LATIHAN-UKL-2

Bagian 1


    public static void main(String[] args) {
        System.out.println("Hello World!");
        Scanner input = new Scanner(System.in);

        System.out.println("=== PROGRAM PENJUMLAHAN DUA MATRIKS ===");
        System.out.print("Masukkan jumlah baris: ");
        int baris = input.nextInt();
        System.out.print("Masukkan jumlah kolom: ");
        int kolom = input.nextInt();

        int[][] matriksA = new int[baris][kolom];
        int[][] matriksB = new int[baris][kolom];
        int[][] hasil = new int[baris][kolom];

        System.out.println("\nMasukkan elemen-elemen Matriks A:");
        for (int i = 0; i < baris; i++) {
            for (int j = 0; j < kolom; j++) {
                System.out.print("A[" + i + "][" + j + "] = ");
                matriksA[i][j] = input.nextInt();
            }
        }

  Program di atas berguna untuk mengisi atau memasukkan data ke dalam Matriks A sebagai bagian dari program penjumlahan dua matriks.
  dengan cara kerja, Program menampilkan judul, meminta jumlah baris dan kolom, lalu membuat tiga matriks (matriksA, matriksB, dan hasil).
  Setelah itu, melalui perulangan for, program meminta pengguna memasukkan nilai untuk setiap elemen Matriks A satu per satu berdasarkan
  posisi baris dan kolomnya.



        System.out.println("\nMasukkan elemen-elemen Matriks B:");
        for (int i = 0; i < baris; i++) {
            for (int j = 0; j < kolom; j++) {
                System.out.print("B[" + i + "][" + j + "] = ");
                matriksB[i][j] = input.nextInt();
            }
        }


   Bagian program diatas digunakan untuk  *memasukkan nilai ke Matriks B*Setelah pengguna mengisi Matriks A, sekarang program meminta pengguna
   mengetik nilai untuk setiap posisi di Matriks B, sesuai jumlah baris dan kolom yang sudah ditentukan sebelumnya.


          for (int i = 0; i < baris; i++) {
            for (int j = 0; j < kolom; j++) {
                hasil[i][j] = matriksA[i][j] + matriksB[i][j];
            }
        }

  Bagian program selanjutnya digunakan untuk menjumlahkan Matriks A dan Matriks B.
  Setiap elemen di posisi yang sama dari kedua matriks dijumlahkan, lalu hasilnya disimpan ke dalam Matriks Hasil.


         System.out.println("\n=== HASIL PENJUMLAHAN MATRIKS ===");
        for (int i = 0; i < baris; i++) {
            for (int j = 0; j < kolom; j++) {
                System.out.print(hasil[i][j] + "\t");
            }
            System.out.println();
    }
    }

  Bagian program terakhir berfungsi untuk **menampilkan hasil penjumlahan dua matriks** ke layar.
  Program mencetak setiap elemen dari **Matriks Hasil** dalam bentuk tabel, sehingga pengguna
  bisa melihat hasil akhir dari penjumlahan Matriks A dan Matriks B.

  screenshot output
  
<img width="1804" height="943" alt="Screenshot 2025-11-04 183736" src="https://github.com/user-attachments/assets/89ae66c7-3d4f-4b66-b441-2f00557db2c9" />


