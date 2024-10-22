Welcome to the Pemrogrman-Berorientasi-Objek wiki!

#### Pengertian Encapsulation : Enkapsulasi adalah suatu cara dari menyembunyikan informasi detail dari suatu class pada pemrograman berorientasi objek dimana penggunaan variabel dan metode hanya dapat diakses melalui kelas yang sama. Dalam konsep encapsulation, variabel di dalam kelas hanya dapat diakses oleh metode yang ada di dalam kelas tersebut. Hal ini dilakukan untuk memastikan bahwa variabel tersebut tidak dapat diubah oleh kelas lain yang tidak memiliki hak akses terhadap variabel tersebut. Encapsulation dibagi menjadi 2 :

1. Information Hidding 
 * Proses yang menyembunyikan informasi dari suatu class sehingga class tersebut tidak dapat diakses dari luar.
* Dengan memberikan akses kontrol "Private" ketika mendeklerasikan atribut atau method
2. Interface to Access Data
untuk melakukan perubahan terhadap atribut yang di information hidding yaitu dengan membuat suatu interface berupa method untuk menginisialisasi atau merubah nilai dari suatu atribut tersebut 

### Jenis - Jensi Hak Akses Encapsulation
1. Public
dalam java yang memungkinkan setiap variabel dan method yang di deklarasikan dalam class public dapat di akses oleh semua class yang sama,subclass atau non subclass yang sama di package yang sama, subclass dan non subclass di package yang berbeda.
2. Protected
dalam java yang dapat di deklarasikan untuk memproteksi suatu class agar setiap variabel dan method yang dideklarasikan tidak dapat di akses oleh non subclass di dalam package yang sama. Dalam class protected, yang dapat mengakses variabel dan methodnya adalah jika methodnya berada pada classnya sama, subclass dan non sub yang sama di packageyang sama, dan subclass di package yang berbeda.
3. Private
suatu class setiap variabel dan method yang berada dalam class private ini hanya dapat diakses oleh class yang sama. Didalam bahasa pemgrograman java class yang bersifat private memproteksi agar semua variabel da nmethodnya tidak dapat di akses oleh semua subclass dan non subclass di package yang sama,dan subclass dan non subclass di package yang berbeda.

### Keuntungan Encapsulation
* Memastikan Keamanan Data
* Menghindari Duplikasi Code
* Menghindari Konflik nama Variabel

### Contoh Code nya pengguna Java
- Code Private Person 
package Person;

public class PersonPrivate {
    // Atribut private hanya bisa diakses di dalam kelas ini
    private String name;  // private: hanya dapat diakses melalui getter dan setter
    private int age;      // private: hanya dapat diakses melalui getter dan setter

    // Constructor untuk inisialisasi atribut
    public PersonPrivate(String name, int age) {
        this.name = name;   // Inisialisasi atribut private
        this.age = age;     // Inisialisasi atribut private
    }

    // Getter untuk name (mengembalikan nilai name)
    public String getName() {
        return name;  // Mengambil nilai name yang private
    }

    // Setter untuk name (mengubah nilai name)
    public void setName(String name) {
        this.name = name;  // Mengubah nilai name yang private
    }

    // Getter untuk age (mengembalikan nilai age)
    public int getAge() {
        return age;  // Mengambil nilai age yang private
    }

    // Setter untuk age (mengubah nilai age)
    public void setAge(int age) {
        if (age > 0) {  // Validasi untuk memastikan usia positif
            this.age = age;  // Mengubah nilai age yang private
        } else {
            System.out.println("Umur harus positif!");
        }
    }

    // Metode untuk menampilkan informasi
    public void displayInfo() {
        System.out.println("Name: " + name);  // Menampilkan name yang private
        System.out.println("Age: " + age);    // Menampilkan age yang private
    }
}





