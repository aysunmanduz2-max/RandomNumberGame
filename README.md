# RandomNumberGame
User number guessing game.

#include <stdio.h> //giriş-çıkış 
#include <stdlib.h> //rand() ve srand() için
#include <time.h> //time her oyunda farklı sayı üretmek için
#include <windows.h> //SetConsoleOutputCP(CP_UTF8)

int main(){
    srand(time(NULL));
    SetConsoleOutputCP(CP_UTF8);
    printf("1 ile 100 arasında bir sayı tuttum. Bakalım kaç denemede bulabileceksin!\n");
    int rastgele_sayi = rand() %100 + 1; //1 ile 100 arasında değer döndürür rand() %100= 0 ile 99 arasında değer döndürür.
    int tahmin;
    int deneme_sayisi=0;
    int tahminler[100];
    
    do{
        printf("Bir sayı gir\n");
        //scanf sonucu bir sayı değil ise demekki 1 dönmeyecek ve uyarı mesajı verilecek.
        /*
        scanf başarısız olduğunda, yanlış karakterler (örneğin abc) hâlâ giriş tamponunda (input buffer) durur.
        getchar() tek tek karakterleri okur.
        Döngü \n (Enter tuşu) gelene kadar bu karakterleri tüketir.
        Böylece buffer temizlenmiş olur ve sonraki scanf düzgün çalışır.*/
        if(scanf("%d",&tahmin) != 1){
            printf("Lütfen sadece sayı giriniz!\n");
            while(getchar() != '\n');
            continue;
        }

        deneme_sayisi++;
        tahminler[deneme_sayisi-1] = tahmin;

        if(tahmin > rastgele_sayi){
            printf("Daha küçük bir sayı gir\n");
        }
        else if(tahmin < rastgele_sayi){
            printf("Daha büyük bir sayı gir\n");
        }
        else{
            printf("TEBRİKLER! %d sayısını %d. denemede buldunuz\n",rastgele_sayi,deneme_sayisi);
        }

        printf("Önceki Tahminleriniz:\n");
        for(int i=0; i<deneme_sayisi; i++){
            printf("%d. tahmininiz = %d\n",i+1,tahminler[i]);
        }
        printf("\n");

    }
    while(tahmin != rastgele_sayi);    

    return 0;

}
