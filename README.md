def penjumlahan(a, b):
    return a + b
def perpangkatan(a, b):
    return a ** b
def perkalian(a, b):
    return a * b
def cm_ke_m(cm):
    return cm / 100
def m_ke_cm(m):
    return m * 100
def desimal_biner(n):
    return bin(n)
def desimal_oktal(n):
    return oct(n)
def desimal_heksa(n):
    return hex(n)
while True:
    print("\n=== MENU UTAMA ===")
    print("1. Aritmatika")
    print("2. Konversi")
    print("3. Ubah Bilangan")
    print("4. Keluar")
    pilihan = input("Pilih menu: ")

    if pilihan == "1":
        print("\n=== ARITMATIKA ===")
        print("1. Penjumlahan")
        print("2. Perpangkatan")
        print("3. Perkalian")
         sub = input("Pilih operasi: ")
        a = float(input("Masukkan bilangan pertama: "))
        b = float(input("Masukkan bilangan kedua: "))
   if sub == "1":
            print("Hasil =", penjumlahan(a, b))
        elif sub == "2":
            print("Hasil =", perpangkatan(a, b))
        elif sub == "3":
            print("Hasil =", perkalian(a, b))
        else:
            print("Pilihan tidak valid!")

    elif pilihan == "2":
        print("\n=== KONVERSI ===")
        print("1. CM ke M")
        print("2. M ke CM")

        sub = input("Pilih konversi: ")
        nilai = float(input("Masukkan nilai: "))

        if sub == "1":
            print("Hasil =", cm_ke_m(nilai), "m")
        elif sub == "2":
            print("Hasil =", m_ke_cm(nilai), "cm")
        else:
            print("Pilihan tidak valid!")

    elif pilihan == "3":
        print("\n=== UBAH BILANGAN ===")
        print("1. Desimal ke Biner")
        print("2. Desimal ke Oktal")
        print("3. Desimal ke Heksadesimal")

        sub = input("Pilih konversi: ")
        n = int(input("Masukkan bilangan desimal: "))

        if sub == "1":
            print("Hasil =", desimal_biner(n))
        elif sub == "2":
            print("Hasil =", desimal_oktal(n))
        elif sub == "3":
            print("Hasil =", desimal_heksa(n))
        else:
            print("Pilihan tidak valid!")

    elif pilihan == "4":
        print("Terima kasih telah menggunakan program ini.")
        break

    else:
        print("Pilihan menu tidak valid!")
