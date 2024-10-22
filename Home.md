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
- Code Private Student
package Student;

import Person.Person;

public class Student extends Person {
    // Atribut khusus untuk subclass Student
    private String studentId;

    // Constructor subclass yang memanggil constructor superclass
    public Student(String name, int age, String address, String studentId) {
        super(name, age, address);  // Memanggil constructor dari superclass Person
        this.studentId = studentId;
    }

    // Method khusus untuk menampilkan informasi Student
    public void displayStudentInfo() {
        System.out.println("Student ID: " + studentId);
        displayInfo();  // Memanggil method dari superclass untuk menampilkan name, age, dan address
    }

    // Method untuk mengupdate student ID
    public void updateStudentId(String newId) {
        this.studentId = newId;
    }
}

Outputnya
Student ID: S12345
Name: Alice
Age: 20
Address: Wonderland

Informasi setelah diubah:
Student ID: S67890
Name: Alice
Age: 20
Address: Wonderland

Pada Code diatas penggunaan atribut dengan hak akses public, private, dan protected pada class Student serta relasinya dengan superclass Person:
1. Hak Akses Private 
Pada Class Student:
Atribut studentId bersifat private:

" private String studentId";

Karena bersifat private, atribut studentId hanya dapat diakses dan diubah melalui getter atau setter yang disediakan dalam class Student.
- Atribut ini tidak bisa diakses langsung dari luar class Student ataupun dari superclass Person.
- Untuk mengubah atau mengakses atribut ini, kita menyediakan method setter (updateStudentId()) dan method getter untuk digunakan dalam operasi manipulasi data.

2. Hak Akses Protected 
Pada Superclass Person:
Atribut name dan age bersifat protected (didefinisikan di Person):

protected String name;
protected int age;

- Atribut name dan age bisa diakses langsung oleh subclass Student karena hak akses protected memungkinkan subclass untuk mengakses atribut
- Di dalam method displayInfo() di class Person, atribut name dan age diakses dan ditampilkan. Class Student bisa memanggil method ini untuk mengakses data tersebut.

3. Hak Akses Public 

public String address;
- Karena address bersifat public, atribut ini dapat diakses langsung dari mana saja, baik dari dalam subclass Student, dari class lain, atau dari luar package.
- Dalam method displayInfo() di superclass Person, atribut address ditampilkan tanpa perlu menggunakan getter, karena hak aksesnya public.

![image](https://github.com/user-attachments/assets/681d7fde-6b73-4af5-90fa-be3d32d3e898)


1. Atribut studentId bersifat private:
- Tidak dapat diakses langsung dari luar class Student.
- Perubahan dilakukan melalui method public seperti updateStudentId().

2 Atribut name dan age bersifat protected di superclass Person:

- Bisa diakses dan dimodifikasi oleh subclass Student secara langsung atau melalui method yang ada di Person.
3. Atribut address bersifat public di superclass Person:
- Dapat diakses dari mana saja, baik dari dalam class, subclass, maupun dari class yang berada di luar package.