# TEASYSHIFT | AKILLI VARDİYA SİSTEMİ KULLANIM KILAVUZU
1. [TeasyShift Nedir?](#teasyshift-nedir)
2. [Neden şirketler/işletmeler için önemli?](#neden-şirketlerişletmeler-için-önemli)
3. [Kullanıcı Tipleri ve Senaryolar](#kullanıcı-tipleri-ve-senaryolar)
   1. [Satış personelleri (ASG,MSG)](#satis-personelleri)
   2. [Firma yetkilisi, yöneticisi](#firma-yetkilisi-yoneticisi)
4. [Uygulama Arayüzü - Kullanıcı Rehberi](#uygulama-arayüzü-kullanıcı-rehberi)
   1. [Admin Paneli | Firma Yetkilisi](#admin-paneli)
      1. [Giriş](#giris)
      2. [Şifre Sıfırlama](#sifre-sifirlama)
      3. [Şifre Değiştirme](#sifre-degistirme)
      4. [Anasayfa](#anasayfa)
      5. [Menü](#menu)
      6. [Sayfalar](#sayfalar)
         1. [Hesaplar](#hesaplar)
            1. [Manuel Slipler](#manuel-slipler)
            2. [Eksik Slipler](#eksik-slipler)
            3. [Fazla Slipler](#fazla-slipler)
            4. [Tabloyu Çevir](#tabloyu-cevir)
            5. [Excel İndir](#excel-indir)
            6. [Bugünkü Hesabı Kapat](#bugunku-hesabi-kapat)
            7. [Notlar](#notlar)
         2. [Raporlar](#raporlar)
         3. [Okutulan Slipler](#okutulan-slipler)
         4. [Bankalar](#bankalar)
         5. [Kullanıcı Hesapları](#kullanici-hesaplari)
            1. [ASG Hesapları](#asg-hesaplari)
            2. [MSG Hesapları](#msg-hesaplari)
            3. [Yetkili Hesapları](#yetkili-hesaplari)
         6. [Satış Tipleri](#satis-tipleri)
         7. [Ayarlar](#ayarlar)
            1. [Slip Ayarları](#slip-ayarlari)
            2. [Satış Görevlisi Ayarları](#satis-gorevlisi-ayarlari)
            3. [Otomasyon Yazılımı](#otomasyon-yazilimi)
   2. [ASG,MSG Personel Uygulaması](#personel-uygulamasi)
      1. [Giriş](#sg-giris)
      2. [Anasayfa](#sg-anasayfa)
      3. [Yeni Vardiya Başlat - Slip Okuma](#yeni-vardiya-slip-okuma)
      4. [Slip Özeti](#slip-ozeti)
      5. [Manuel Slip Girişi](#manuel-giris)
      6. [Slip Özeti (Manuel Slip Girişi Sonrası)](#manuel-slip-ozeti)
      7. [Diğer Satış Tipleri](#diger-satis-tipleri)
      8. [Vardiya Sonu](#vardiya-sonu)
5. [Sıkça Sorulan Sorular](#sikca-sorulan-sorular)
             

## TeasyShift nedir? <a name="teasyshift-nedir"></a>
 - TeasyShift akıllı vardiya sistemi; POS sliplerini otomatik algılar, kayıt altına alır, banka ve otomasyon verilerini karşılaştırarak vardiyaların sorunsuz yönetilmesini sağlar. Projenin amacı, herhangi bir işletmede satış elemanlarının topladığı satış ve POS sliplerinin otomatik ve hatasız bir şekilde dijital sisteme aktarılmasını sağlamaktır.

## Neden şirketler/işletmeler için önemli?<a name="neden-şirketlerişletmeler-için-önemli"></a>
 - POS slipleri günümüzde yaygın olarak kullanılmaktadır ve genellikle satın almaların kanıtı olarak işlev görür. Bu nedenle, harcamaların takibi yapılırken bu sliplerin saklanması çok önemlidir. Bir işletmede çalışan satış personelleri ise bu slipleri muhasebeciye göndererek veya kendileri manuel olarak işlemektedir. Bu süreç zaman alıcıdır ve insan faktörünün şirketin finansal tablolarında belirsizliklere yol açabilecek hatalara neden olma riski taşımaktadır.

 - TeasyShift ise fiziksel POS sliplerini dijitalleştirerek, manuel raporlamayla ilgili sorunların çoğunu çözmektedir. Şirket maliyetlerini azaltarak ve zamandan tasarruf sağlayacak şekilde süreci daha verimli hale getirmekle kalmaz, aynı zamanda verilerin doğruluğunu ve kontrolünü de arttırmaktadır.

## Kullanıcı Tipleri ve Senaryolar <a name="kullanıcı-tipleri-ve-senaryolar"></a>
    
1. **Satış personelleri (ASG, MSG)** <a name="satis-personelleri"></a>
    <br>Petrol Ofisi tarafından pilot olarak seçilen bazı akaryakıt istasyonlarında kullanılan TeasyShift akıllı vardiya sisteminin kullanıcı tiplerinden biri satış personelleridir. Akaryakıt istasyonlarında ise bu satış personelleri ASG (Akaryakıt Satış Görevlileri) ve MSG (Market Satış Görevlileri) olmak üzere ikiye ayrılmaktadır. 

    Satış personelleri uygulamayı sadece cep telefonları aracılığıyla kullanabilmektedir. Personeller akıllı telefonlarının kamerasını kullanarak slipleri okutuyor ve geliştirilen OCR ve derin öğrenme modelleri sayesinde slipteki bilgiler otomatik olarak alınıyor. Bu sayede doğruluk oranı %100’e çok yakın oluyor. Banka satışlarının dışında kalan nakit, veresiye gibi diğer satış tiplerini ise uygulama üzerinden girerek, vardiyasının sonunda hesap toplamını görmüş oluyor. 

2. **İstasyon yetkilisi, yöneticisi** <a name="firma-yetkilisi-yoneticisi"></a>
    <br>TeasyShift akıllı vardiya sistemi, POS sliplerini otomatik olarak okuyup süreci dijitalleştirirken, kontrollü bir şekilde hataları minimuma indirmeyi amaçlar. Bu sebeple, otomasyon ve banka sistemleriyle entegre olarak gelen bu bilgileri tablo/rapor şeklinde istasyon yetkilisine gösterir. 


    İstasyon yetkilisi uygulamaya hem akıllı telefonundan, hem tabletinden hem de bilgisayarından erişebilmektedir. Satış personellerinin bir günde hangi bankadan ne kadar satış gerçekleştirdiğini, nakit, veresiye gibi diğer satış tiplerinden ne kadar tutarda giriş yaptığını “Raporlar” sayfasından inceleyebilir ve düzenlemeler yapabilir. 


    Anlaşmalı olan bankaları, slip dışında kayıt oluşturulabilecek diğer satış tiplerini ekleyebilmektedir.


    Personel hesaplarını yönetebilir, şifreleri ile uygulama giriş yaptırabilir.

## Uygulama Arayüzü - Kullanıcı Rehberi <a name="uygulama-arayüzü-kullanıcı-rehberi"></a>
**1. Admin Paneli | İstasyon Yetkilisi** <a name="admin-paneli"></a>
 - TeasyShift istasyon yetkilisi/admin paneli sayfalarına hem desktop üzerinden hem de mobil veya tabletiniz üzerinden ulaşabilirsiniz.

    **1.1 Giriş Sayfası** <a name="giris"></a>
    - TeasyShift ile çalışmaya başlamak için istasyon yetkilisinin sisteme giriş yapması gerekmektedir. Aşağıdaki adımları izleyiniz:

        1. Sistem tarafından onaylanan e-posta adresinizi ilgili alana giriniz.
        2. Şifrenizi ilgili alana giriniz. Yanındaki ikonuna tıklayarak şifrenizin görünürlüğünü kapatabilir veya açabilirsiniz.
        3. Sisteme giriş yapmak için **"Giriş Yap"** butonuna tıklayınız.
        4. Şifrenizi unuttuysanız veya sıfırlamak isterseniz **"Şifremi Unuttum"** butonuna tıklayınız.

    **1.2 Şifre Sıfırlama Sayfası** <a name="sifre-sifirlama"></a>
    - TeasyShift şifrenizi unuttuysanız veya değiştirmek istiyorsanız aşağıdaki adımları uygulayınız.
        1. Şifremi unuttum butonuna tıklayınız <br> <img src="images/user-guide/login.png" width="50%">
        2. İlgili alana e-posta adresinizi giriniz. <br> <img src="images/user-guide/forgot_password.png" width="50%">
        3. E-postanızı kontrol ediniz ve mailden gelen bağlantıya tıklayınız.
        4. Açılan sayfada şifrenizi değiştiriniz. <br> <img src="images/user-guide/reset_password.png" width="50%">
        5. Sonrasında giriş sayfasına yönlendirileceksiniz. Yeni şifrenizle giriş yaparak kullanmaya devam edebilirsiniz.

    **1.3 Şifre Değiştirme** <a name="sifre-degistirme"></a>
    - TeasyShift parolanızı değiştirmek ve çıkış yapmak için sağ üstte bulunan kullanıcı ikonuna tıklayınız. Parolanızı değiştirmek için aşağıdaki adımları izleyiniz.
        1. Sağ üstte bulunan butona tıklayıp menüyü açınız. <br> <img src="images/user-guide/home.png" width="50%"> 
        2. Ardından **"Parola Değiştir"** butonuna tıklayınız. <br> <img src="images/user-guide/change_password_button.png" width="50%">
        3. İlgili alanları doldurunuz.
        4. Ardından **"Kaydet"** butonuna tıklayarak oluşturduğunuz yeni şifreyi kaydediniz. <br> <img src="images/user-guide/change_password.png" width="50%"> 

    **1.4 Anasayfa** <a name="anasayfa"></a>
    - Teasyshift istasyon yetkili personel anasayfasında uygulamanın güncel versitonu ve hata düzeltmeleri ile ilgili bilgileri görürsünüz.

    **1.5 Menü** <a name="menu"></a>
    - Anasayfanın sol üstünde bulunan <img src="images/user-guide/menu-icon.png" width="20" height="20" style="transform: scaleX(-1)"> menü butonuna tıklayarak aşağıdaki sayfalara ulaşabilirsiniz.
      1. **Hesaplar**: Seçtiğiniz tarihe ait satış personellerinizin yaptığı tüm satışları tablo şeklinde buradan görüntüleyebilir, düzenleme yapabilirsiniz.
      2. **Raporlar**: Seçtiğiniz tarih aralığına göre toplam satışlarınızı buradan görüntüleyebilirsiniz.
      3. **Okutulan Slipler**: Seçtiğiniz tarih ve filtrelere göre okutulan sliplerinize ait listeyi buradan görüntüleyebilirsiniz.
      4. **Bankalar**: POS anlaşmanız olan bankaları bu sayfadan ekleyebilir, silebilir ve düzenleme yapabilirsiniz.
      5. **Kullanıcı Hesapları**: ASG, MSG ve yönetici hesaplarına buradan erişebilir, yeni hesap ekleyebilir veya hesapları silebilirsiniz. ASG ve MSG personellerinin girişleri için gereken firma koduna, şifrelere ve QR koduna buradan erişebilirsiniz.
      6. **Satış Tipleri**: Satış personellerinizin slip dışında kayıt oluşturabilecekleri satış tiplerini (nakit gibi) buradan ekleyebilir, silebilir ve düzenleme yapabilirsiniz.
      7. **Ayarlar**: Firmanıza ait ayarları bu sayfadan yapabilirsiniz.
    <br><img src="images/user-guide/menu.png" width="50%">

    **1.6 Sayfalar** <a name="sayfalar"></a>

    **1.6.1 Hesaplar** <a name="hesaplar"></a>
    - Seçtiğiniz tarihe göre satış personellerinizin yaptığı tüm satışları tablo şeklinde buradan görüntüleyebilir, düzenlemeler yapabilirsiniz.
    - O güne ait AutoExpress, AutoMatic, normal satış, akaryakıt toplamı, market toplamı ve genel toplamı görebilirsiniz. 
    - Satış personellerinizin hangi bankadan ne kadar tutarda satış yaptığı bilgisi, otomasyon ve banka sistemleriyle entegre olarak karşınıza gelir. Bu sayede satış personellerinizin o günkü vardiyasında yaptığı toplam satışı inceleyebilirsiniz.
    - Sayfanın üst kısmında bulunan satış türleri firmanızın ait olduğu marka bazlı değişmektedir.
      - Firmanız Petrol Ofisi bünyesinde bulunuyorsa: <br>  <img src="images/user-guide/po_automation_sales.png" width="50%">
      - Firmanız Shell bünyesinde bulunuyorsa: <br>  <img src="images/user-guide/shell_automation_sales.png" width="50%">
      - Firmanız Opet bünyesinde bulunuyorsa: <br>  <img src="images/user-guide/opet_automation_sales.png" width="50%">
    - Banka/Personel kesişimi tablo hücresine tıkladığınızda tablo hücreleri yeşil renk olur. İlgili hücreye tıkladığınızda otomatik okutulan slipler ve manuel olarak eklenip onaylanmış sliplerin ayrıntılarını inceleyebileceğiniz sayfaya yönlendirilirsiniz.
    <br><img src="images/user-guide/sg_slips_table_cell.png" width="50%">
    <br><img src="images/user-guide/sg_slips_page.png" width="50%">
    - Satış personellerinin uygulamada ilgili alana girdikleri diğer satış tiplerini(nakit, veresiye vb.) ve banka toplamanı(sadece entegrestyon süreci tamamlanmamış bankalar.) tablo hücrelerinin yanında bulunan düzenleme <img src="images/user-guide/edit_icon.png" width="20" height="20"> ikonuna tıklayarak değiştirebilirsiniz.
    - Tablonun altında ve yanında bulunan  <img src="images/user-guide/scrollbar.png" width="250">  kaydırma çubuklarını kullanarak yatay ve dikey olarak tablodaki diğer tüm bilgilere erişebilirsiniz.

    - Hesaplar sayfası üzerinden erişebileceğiniz diğer özellikler aşağıdaki gibidir:
    <br> <img src="images/user-guide/balance.png" width="50%">
 
      - **1.Manuel Slipler** <a name="manuel-slipler"></a>: Satış personellerinizin manuel olarak eklediği sliplerin bilgisi ne ulaşabileceğiniz sayfaya yönlendirme yapar.
          - Bu sayfada satış personelerinizin manuel olarak eklediği slipleri görüntüleyebilir, düzenleyebilir veya silebilirsiniz.
          - Manuel eklenen slipler firma yetkilisi onaylamadan güncel hesaba dahil edilmez.
          - Manuel olarak eklenmiş onaylanmayan slip: <br><img src="images/user-guide/not_approved_manual_slip.png" width="50%"> 
          - Manuel olarak eklenmiş onaylanan slip: <br><img src="images/user-guide/approved_manual_slip.png" width="50%"> 
          - Slip fotoğrafının altında yer alan kaydırma çubukları ve ikonlar sayesinde fotoğrafı döndürebilir, yakınlaştırıp, uzaklaştırabilirsiniz. <br>  <img src="images/user-guide/zoom_in_zoom_out_buttons.png" width="50%"> 
      - **2.Eksik Slipler** <a name="eksik-slipler"></a>: Banka tarafından sistemimize yüklenmiş kayıtlarda satış görünmesine rağmen, personelleriniz tarafından okutulan bir slip bulunmayan durumlarda, ilgili satış bilgilerine ulaşabileceğiniz sayfaya yönlendirme yapar.
          - Bu sayfada seçtiğiniz filtrelere göre listeleme yapabilir ve eksik olan slipin ilgili personele atanması işlemlerini gerçekleştirebilirsiniz.
          - Eksik slip listesi: <br><img src="images/user-guide/missing_slip_page.png" width="50%"> 
          - Eksik slipi satış görevlisine atama: <br><img src="images/user-guide/assign_sg_to_slip.png" width="50%"> 
      - **3.Fazla Slipler** <a name="fazla-slipler"></a>: Banka tarafından sistemimize yüklenmiş satış kayıtlarında bulunmayan fakat personelleriniz tarafından sisteme okutulmuş sliplere ait bilgilere ulaşabileceğiniz sayfaya yönlendirme yapar.
          - Bu slipin yanlış okutulduğunu düiünüyorsanız **"Raporla"** butona tıklayarak slipe ait bilgileri güncelleyebilir veya slipi hesabınızdan silebilirsiniz. 
          - Fazla slip listesi: <br><img src="images/user-guide/slip_not_in_bank_transactions.png" width="50%">  
          - Okutulan slipi raporlama ekranı: <br><img src="images/user-guide/report_readed_slip.png" width="50%">
          - Sol tarafta bulunan slip fotoğrafı üzerinde yakınlaştırma iconu  <img src="images/user-guide/zoom_icon.png" width="20" height=20> bulunmaktadır. İkona tıklayarak slip fotoğrafını büyütebilir ve ayrıntılı bir şeklilde inceleyebilirsiniz. Fotoğrafı kapatmak için çarpı  <img src="images/user-guide/close_icon.png" width="20" height="20">  ikonuna tıklayınız.
          -  <img src="images/user-guide/zoom_slip.png" width="50%"> 
      - **4.Tabloyu Çevir** <a name="tabloyu-cevir">:
          - Hesaplar tablosunun görüntüsünü sola doğru çevirmek istersiniz resimdeki 4 numaralı butona tıklayabilirsiniz.
          - Tablonun çevrilmemiş görüntüsü <br><img src="images/user-guide/balance_not_transpose.png" width="50%">  
          - Tablonun çevrilmiş görüntüsü <br><img src="images/user-guide/balance_transpose.png" width="50%">  
      - **5.Excel İndir** <a name="excel-indir">:
          - O günki hesaba ait Excel tablosunu bilgisayarınıza indirmek için yukarıdaki resimde bulunan **"5 numaralı"** butona tıklamanız yeterlidir. Daha sonrasında dosyayı bilgisayarınızın **"İndirilenler"** klasöründe bulabilirsiniz.
      - **6.Bugünkü hesabı kapat** <a name="bugunku-hesabi-kapat">:
          - Seçtiğiniz güne dair olan hesabı kapatmak için bu butona tıklamanız yeterlidir.:
            - Hesabın kapatılması durumunda satış görevlileriniz vardiyadaki satışlarını, firma yetkilileriniz banka ve diğer satış türlerine dair bilgileri giremeyecektir.<br><img src="images/user-guide/close_day.png" width="50%">  
      - **7.Notlar** <a name="notlar">:
          - O günün hesabına ait firmanıza ait yetkili personeller ilgili alana açıklamalarını yazıp **"+ Notu Kaydet"** butonuna tıklayarak not ekleyebilir, düzenleyebilir veya silebilir. <br> <img src="images/user-guide/note_area.png" width="50%">

    **1.6.2 Raporlar** <a name="raporlar">
      - Seçtiğiniz tarih aralığına göre yapılan tüm satışları bu sayfada görüntüleyebilirsiniz. <br> <img src="images/user-guide/report.png" width="50%">
      - Sayfanın üst kısmında bulunan satış türleri firmanızın ait olduğu marka bazlı değişmektedir.
        - Firmanız Petrol Ofisi bünyesinde bulunuyorsa: <br>  <img src="images/user-guide/po_report_automation_sales.png" width="50%">
        - Firmanız Shell bünyesinde bulunuyorsa: <br>  <img src="images/user-guide/shell_report_automation_sales.png" width="50%">
        - Firmanız Opet bünyesinde bulunuyorsa: <br>  <img src="images/user-guide/opet_report_automation_sales.png" width="50%">
    
    
    **1.6.3 Okutulan Slipler** <a name="okutulan-slipler">
    - Seçtiğiniz tarihe göre satış personellerinizin okuttuğu slipleri bu sayfadan listeleyebilir, filtere ve sıralama ölçütlerini uygulayabilirsiniz.
    - Slip bilgilerinin göründüğü kutunun sağ altında bulunan **"Raporla"** butonuna tıklayarak otomatik okunmuş ve yanlış okutulduğunuzu düşündüğünüz slipi düzenleyebilir veya hesabınızdan silebilirsiniz.
    <br><img src="images/user-guide/readed_slips.png" width="50%">
    <br><img src="images/user-guide/report_readed_slip.png" width="50%">

    **1.6.4 Bankalar** <a name="bankalar">
    - POS anlaşmanızın olduğu bankaları bu sayfadan listeyebilir, ekleyebilir, silebilir veya düzenlemeler yapabilirsiniz.
    <br><img src="images/user-guide/bank_list.png" width="50%">
    - Entegrasyon süreci tamamlanmış banka:
    <br><img src="images/user-guide/bank_integrationed.png" width="50%">
    - Entegrasyon süreci tamamlanmamış banka:
    <br><img src="images/user-guide/bank_not_integrationed.png" width="50%">
     - Sisteme banka eklemek için:
       -  **"+ BANKA EKLE"** butonuna tıklayınız.
        <br><img src="images/user-guide/bank_add_button.png" width="50%">
       - Açılan sayfada bulunan listeden sisteme eklemek istediğiniz banka adını seçiniz ve **"DEVAM ET"** butonuna tıklayınız.
        <br><img src="images/user-guide/bank_add_page.png" width="50%">
       - Seçtiğiniz banka için başvuru sürecini başlatmak üzere olduğunuza dair bir uyarı alacaksınız. **"İPTAL"** butonuna tıklayarak süreci başlatmadan sonlandırabilir veya **"DEVAM ET"** butonuna tıklayarak sürece devam edebilirsiniz.
        <br><img src="images/user-guide/bank_approve_modal.png" width="50%">
       - Açılan banka entegrasyonu sayfasından, süreci başlattığınız banka için adımları takip etmeniz gerekmektir. Bu adımları tamamladıktan sonra seçilen bankaya ait POS satış verileri otomatik olarak sisteme yansıyacaktır. (Satış görevlilerinizin vardiya alabilmesi için tüm entegrasyon adımlarını tamamlamanız gerekli değildir. İşyeri numaralarınızı girmeniz vardiya için yeterlidir.)
       
       -  **Adım 1:**
          -   **"FORM İNDİR"** butonuna tıklayarak formu indiriniz. İndirdiğiniz formu doldurup ilgili bankaya iletmelisiniz.
          -   Ardından **"DEVAM"** butonuna tıklayıp Adım 2'ye geçiniz
       -  **Adım 2:**
          -  İlgili bankaya ait işyeri numalarınızı **"İşyeri numarası ekle"** butonuna tıklayarak giriniz. Birden fazla var ise lütfen hepsini giriniz.
          -  İlgili alanın sağ tarafında bulunan çarpı ikonuna tıklayarak işyeri numaranızı silebilirsiniz.
          -  Sonraki adıma geçmek için **"DEVAM"** butonuna tıklayarak Adım 3' e geçebilirsiniz. **"İPTAL"** butonuna tıklayarak bir önceki adıma geri dönebilirsiniz.
            <br><img src="images/user-guide/bank_step_merchant_number_1.png" width="50%">
            <br><img src="images/user-guide/bank_step_merchant_number_2.png" width="50%">
            <br><img src="images/user-guide/bank_step_merchant_number_3.png" width="50%">  
       - **Adım 3:**
         - Adım 1'de doldurup şubenize ilettiğiniz form karşılığında bankanız tarafından size bir kullanıcı adı ve şifre iletilecek. Size verilen bu kullanıcı adı ve şifre ile ilgili alanları doldurunuz.
         - ***Bankanızın bu bilgileri size iletmesi 15 günü bulabilir***
         - Ardından **"DEVAM"** butonuna tıklayınız. Kullanıcı adı ve şifrenizin doğru olması durumunda Adım 4'e devam edebilirsiniz.             
         <br><img src="images/user-guide/bank_step_username_password.png" width="50%">  
       - **Adım 4:**
         - Bütün adımlar tamamlandıktan sonra artık hazırsınız. **"Onayla"** butonuna tıklayarak banka entegrasyon sürecini tamamlayabilirsiniz.
        <br><img src="images/user-guide/bank_step_approve.png" width="50%">    
    
     - Sisteme eklediğiniz bankaya dair düzenleme yapmak içim:
       - Banka bilgilerinin gösterildiği kartların sağ tarafında bulunan üç noktaya <img src="images/user-guide/edit_menu_icon.png" width="20" height="20"> tıklayarak entegrasyon sürecini düzenleyebilir veya **"Sil"** butonuna tıklayarak sistemden kaldırabilirsiniz.
       - ***Sistemden bankayı kaldırmanız halinde önceki satışlarınız bu durumdan etkilenmez. Geçmiş tarihli "Raporlar" ve "Hesaplar" sayfalarında o bankaya ait satışlarınızı görüntülemeye devam edebileceksiniz***
       <br><img src="images/user-guide/bank_list_edit.png" width="50%">
       <br><img src="images/user-guide/bank_edit_menu.png" width="50%">

   
    **1.6.5 Kullanıcı Hesapları**<a name="kullanici-hesaplari">
    - **1.6.5.1 ASG (Akaryakıt Satış Görevlisi) Hesapları:**<a name="asg-hesaplari">
      - İstasyon yetkilisi olarak ASG hesaplarını inceleyebilir, personel şifrelerine buradan erişebilirsiniz. Bu sayfada Akaryakıt Satış Görevlilerinin Teasyshift uygulamasına giriş yapabilmeleri için gerekli olan bilgileri içermektedir. İstasyon kodu ve şifreleri ile veya QR kodu okutarak giriş yapabilirler.
      <br><img src="images/user-guide/asg_list.png" width="50%">
      - Sistem güvenliğini sağlamak amacıyla, sayfaya ilk girdiğiniz şifreler "********" olarak görünmektedir. ASG isminin altında bulunan anahtar ikonuna tıklayarak şifreleri görünür hale getirebilirsiniz.
      <br><img src="images/user-guide/asg_password_not_showing.png" width="50%">
      <br><img src="images/user-guide/asg_password.png" width="50%">
 
      - ASG bilgilerinin gösterildiği kartların sağ tarafında bulunan üç noktaya <img src="images/user-guide/edit_menu_icon.png" width="20" height="20"> tıklayarak seçtiğiniz ASG'nin QR koduna erişebilir veya personeli sistemden kaldırabilirsiniz.
      - ***Sistemden personelinizi kaldırmanız halinde personel artık sisteme giriş yapamayacak fakat önceki vardiyalarında kayıp olmayacak. Geçmiş "Raporlar" ve "Hesaplar" sayfalarında ilgili personelerin satışlarını görüntelemeye devam edebileceksiniz.***
      <br><img src="images/user-guide/asg_edit_menu.png" width="50%"> 
      <br><img src="images/user-guide/asg_qr.png" width="50%">

    - **1.6.5.2 MSG (Market Satış Görevlisi) Hesapları:**<a name="msg-hesaplari">
      - İstasyon yetkilisi olarak MSG hesaplarını inceleyebilir, personel şifrelerine buradan erişebilir veya yeni MSG hesabı ekleyebilirsiniz. Bu sayfada Market Satış Görevlilerinin Teasyshift uygulamasına giriş yapabilmeleri için gerekli olan bilgileri içermektedir. İstasyon kodu ve şifreleri ile veya QR kodu okutarak giriş yapabilirler.
      <br><img src="images/user-guide/msg_list.png" width="50%">
      - Sistem güvenliğini sağlamak amacıyla, sayfaya ilk girdiğiniz şifreler "********" olarak görünmektedir. Msg isminin altında bulunan anahtar ikonuna tıklayarak şifreleri görünür hale getirebilirsiniz.
      <br><img src="images/user-guide/msg_password_not_showing.png" width="50%">
      <br><img src="images/user-guide/msg_password.png" width="50%">
 
      - MSG bilgilerinin gösterildiği kartların sağ tarafında bulunan üç noktaya <img src="images/user-guide/edit_menu_icon.png" width="20" height="20"> tıklayarak seçtiğiniz MSG'nin QR koduna erişebilir veya personeli sistemden kaldırabilirsiniz.
      - ***Sistemden personelinizi kaldırmanız halinde personel artık sisteme giriş yapamayacak fakat önceki vardiyalarında kayıp olmayacak. Geçmiş "Raporlar" ve "Hesaplar" sayfalarında ilgili personelerin satışlarını görüntelemeye devam edebileceksiniz.***
      <br><img src="images/user-guide/msg_edit_menu.png" width="50%"> 
      <br><img src="images/user-guide/msg_qr.png" width="50%">
      - Yeni MSG hesabı eklemek için:
        - **"+ YENİ HESAP EKLE"** butonuna tıklayınız. 
        - Ardından ilgili alana MSG ismini giriniz.
        - **"HESABI OLUŞTUR"** butonuna tıklayınız.
        <br><img src="images/user-guide/add_msg_button.png" width="50%"> 
        <br><img src="images/user-guide/add_msg_page.png" width="50%"> 
    
    - **1.6.5.3 Yönetici/Yetkili Hesapları:**<a name="yetkili-hesaplari">
      - Bu sayfadan yetkili hesapları inceleyebilir, yeni yetkili hesabı ekleyebilir veya sistemden silebilirsiniz.
      <br><img src="images/user-guide/authorized_user_list.png" width="50%">
      - Yetkili hesap bilgilerinin gösterildiği kartların sağ tarafında bulunan üç noktaya <img src="images/user-guide/edit_menu_icon.png" width="20" height="20"> tıklayarak seçtiğiniz personeli sistemden kaldırabilirsiniz.
      <br><img src="images/user-guide/authorized_user_edit_menu.png" width="50%"> 
      - Yetkili hesabu eklemek için:
        - **"+ YENİ HESAP EKLE"** butonuna tıklayınız. 
        - Ardından ilgili alanları doldurunuz.
        - **"HESABI OLUŞTUR"** butonuna tıklayınız.
        <br><img src="images/user-guide/add_authorized_user_button.png" width="50%"> 
        <br><img src="images/user-guide/add_authorized_user_page.png" width="50%"> 
   
    **1.6.6 Satış Tipleri**<a name="satis-tipleri">
    - Satış personellerinizin slip dışında kayıt oluşturabilecekleri satış tiplerini(nakit, veresiye vb.) buradan ekleyebilir, silebilir veya düzenleyebilirsiniz.
    <br><img src="images/user-guide/other_transaction_type_page.png" width="50%">
    - Ana satış tipine bağlı olan alt satış tiplerini görmek için ok <img src="images/user-guide/chevron_icon.png" width="20" height=20> ikonuna tıklamanız yetrlidir.
    <br><img src="images/user-guide/other_transaction_type.png" width="50%">
    <br><img src="images/user-guide/other_transaction_subtype.png" width="50%">
    - Satış tipine ait bilgilerin gösterildiği kartın sağ tarafında bulunan üç noktaya <img src="images/user-guide/edit_menu_icon.png" width="20" height="20"> tıklayarak  satış tipini düzenleyebilir veya silebilirsiniz.
    - ***Satış tipini silmeniz durumunda bu satış tipiyle bir daha veri girişi yapılamayacak fakat daha önceki satışlarınızda kayıp olmayacaktır. Geçmiş "Raporlar" ve "Hesaplar" sayfasında görüntülemeye devam edebileceksiniz.***
    <br><img src="images/user-guide/other_transaction_type_edit.png" width="50%">
    - Sağ tarafta bulunan çarpı <img src="images/user-guide/delete_icon_red.png" width="20" height="20"> ikonuna tıklayarak istediğiniz alt tipi silebilirsiniz.
    <br><img src="images/user-guide/other_transaction_type_edit_page.png" width="50%">
    - Yeni bir satış tipi eklemek için:
      - **"+ SATIŞ TİPİ EKLE"** butonuna tıklayınız
      - Yeni satış tipi eklemek için ilgili alanları doldurmanız gerekmektedir.
        - Satış tipi ismi (*Zorunlu alan),
        - Personel türü,
        - Alt tip
      - "+ Alt tip ekle" butonuna tıklayarak dilersiniz ilgili satış tipi için alt tip oluşturabilirsiniz. Oluşturmak istediğini için de isim girmeniz ve personel türü seçmeniz gerekmektedir. Birden fazla alt tip ekleyebilirsiniz.
      - Sağ tarafta bulunan çarpı <img src="images/user-guide/delete_icon_red.png" width="20" height="20"> ikonuna tıklayarak istediğiniz alt tipi silebilirsiniz.
      - **"KAYDET"** butonuna tıklayarak satış tipini kaydedin.
      <br><img src="images/user-guide/other_transaction_type_edit_page.png" width="50%">
  
  
    **1.6.7 Ayarlar**<a name="ayarlar">
    - Firma ayarları sayfasında aşağıdaki bilgilere göre düzenlemeler yapabilirsiniz.
      <br><img src="images/user-guide/firm_settings.png" width="50%">
      
      - **1.6.7.1 Sliplerin Ayarları**<a name="slip-ayarlari">
        - Bu alana sliplerin çıktı tarihinden en fazla kaç gün geçtikten sonra eklenebileceği bilgisini sayı ile girmeli ve **"KAYDET"** butonuna basmalısınız.
        <br><img src="images/user-guide/slip_read_day.png" width="50%">
       
      - **1.6.7.2 Satış Görevlisi Ayarları**<a name="satis-gorevlisi-ayarlari">
        - Vardiya sonunda satış görevlilerinize hesap açığı/fazlalığı bilgilerini gösterip göstermeyeceği ayarını buradan yapabilirsiniz.
        - Ardından **"KAYDET"** butonuna basmalısınız.
        - ***Vardiya sonunda satış görevlisinin okuttuğu slip ve girdiği diğer satışlar (nakit, veresiye vb.) toplamı ile otomasyon sistemine girilen satışlar arasındaki pozitif bir fark, hesap fazlalığını ifade ederken, negatif bir fark ise hesap açığı anlamına gelir.***
         <br><img src="images/user-guide/firm_settings_sg.png" width="50%">
      - **1.6.7.3 Otomasyon Yazılımı**<a name="otomasyon-yazilimi">
        <br><img src="images/user-guide/firm_settings_automation.png" width="50%">


**2. ASG, MSG Personel Uygulaması** <br><a name="personel-uygulamasi">
- Satış personelleri (ASG, MSG) Teasyshift uygulamasını yalnızca mobil cihazlarından giriş yaparak kullanabilmektedir.
  **2.1 Giriş Sayfası** <a name="sg-giris">
  - Teasyshift uygulamasını mobil cihazdan açtığınız zaman ilk karşınıza çıkan, istasyon yetkilisinin giriş sayafasıdır. Personel girişi yapmak için aşağıdaki adımları izleyiniz:
    - Sayfanın alt kısmında bulunan **"Personel Girişi"** yazan butona tıklayınız.
    <br><img src="images/user-guide/sg_login_2.jpeg" width="50%">
    - Karşınıza çıkan sayfada personel girişi için iki seçeneğiniz bulunmaktadır.
      - 1. İlgili alana istasyon kodu ve şifrenizi girerek **"GİRİŞ YAP"** butonuna tıklayarak giriş yapmak.
      - 2. **"QR KOD OKUT"** butonuna tıklayarak firma yetkilisinde bulunan QR kodu okutarak sisteme giriş yapmak.
    <br><img src="images/user-guide/sg_login.jpeg" width="45%"> <img src="images/user-guide/sg_qr_scanner.jpeg" width="45%">
  
  **2.2 Ana Sayfa**<a name="sg-anasayfa">
  - **"+ YENİ VARDİYA BAŞLAT"** butonuna tıklayarak yeni bir vardiya başlatabilir, elinizdeki slipleri kamera yardımıyla okutarak veya manuel olarak sisteme girebilirsiniz.
  - **"ÖNCEKİ VARDİYAYA DÖN"** butonuna tıklayarak bir önceki vardiyanızı kontrol edebilir, hata varsa düzeltebilir ve değişiklik yapabilirsiniz.
  <br><img src="images/user-guide/sg_home.jpeg" width="45%"> 
  - Çıkış yapmak için sağ üstte bulunan kullanıcı ikonuna <img src="images/user-guide/user_icon.png" width="20" height="20"> tıklayınız. Açılan menüden **"Oturumu Kapat"** butonuna tıklayınız.
  <br><img src="images/user-guide/sg_menu.jpeg" width="45%">


  **2.3 Yeni Vardiya Başlat - Slip Okuma Sayfası** <a name="yeni-vardiya-slip-okuma">
  - Slip okutma sayfasında, elinizdeki slipleri kamera yardımıyla okutmanız gerekmektedir. Satış personellerinin dikkat etmesi ve izlemesi gerekn yol şunlardir:
    - Slip üzerindeki tarih, işyeri numarası, onay kodu gibi bilgilerin okunabilir olması gerekmektedir. Bu bilgilerden okunmayan veya silik olan varsa sistem bu slipleri okuyamayacaktır.
    - Elinizdeki slipi okuturken, slip şeklinde olan göstergenin içine yerleştirmeniz gerekmektedir. Gösterglerin durumu aşağıda belirtilmiştir.
    <br><img src="images/user-guide/slip_guideline.png" width="50%">
       
    - Kamera yardımıyla slipleri okuturken Teasyshift sizi uyarılarla ve göstergelerle yönlendirir. İstasyon yetkilinizin ayarladığı günden önceki günlere ait slipleri sisteme yükleyemezsiniz.
    <br><img src="images/user-guide/slip_read_screen.png" width="50%">
    - Elinizdeki tüm slipleri okuttuktan sonra "İŞLEMİ BİTİR" butonuna tıklayınız.
  **2.4 Slip Özeti Sayfası**<a name="slip-ozeti">
  - Slip özeti sayfasında, toplamda okunan otomatik slip sayısını görebilirsiniz.
    - Eğer elinizde daha fazla slip varsa veya okutamadığınız bir slip mevcutsa **"+ Yeni Slip Ekle"** butonuna tıklayınız. Bu buton sizi, kamera yardımıyla slip okutma sayfasına yönlendirecektir.
    <br><img src="images/user-guide/sg_warning.png" width="50%">
    - Kamera yardımıyla otomatik olarak tanıtamadığınız slipler varsa **"> Sonraki Adıma Geç"** butonuna tıklayarak manuel slip ekleme sayfasına devam edebilirsiniz.
    <br><img src="images/user-guide/sg_slip_summary.jpeg" width="45%">

  **2.5 Manuel Slip Girişi Sayfası**<a name="manuel-giris">
  - Kamera yardımıyla otomatik olarak okutamadığınız ve sisteme ekleyemediğiniz slipleri, manuel olarak buradan ekleyebilirsiniz.
    - Slip fotoğrafını kamera ikonuna tıklayarak <img src="images/user-guide/camera_icon.png" width="20" height="20"> çekiniz. Eğer fotoğraf net değilse, bulanıksa veya okunamıyorsa <img src="images/user-guide/trash_icon.png" width="20" height="20"> ikonuna tıklayarak fotoğrafı siliniz ve tekrar çekiniz.
    - Slipin üzerindeki bilgileri, aşağıda bulunan ilgili alanlara yazınız.
      - Slip Türü: Fotoğrafını çektiğiniz slipe dair ödeme, yurtiçi bir kartla yapıldıysa **"Yurtiçi Slip"** olarak işaretlenirken, yurtdışı kartı ile yapıldıysa **"Yurtdışı Slip"** olarak belirtilir.
        <br><img src="images/user-guide/manual_slip_type_input.png" width="50%"> 
      - Tarih ve saat: Tarih ve saat seçimi için giriş alanının üstüne tıklamanız gerekmektedir. Ardından tarih ve saat seçimi yapabileceğiniz alan açılacak. Slipin üzerinde yazan tarih ve saati girmelisiniz.
         <br><img src="images/user-guide/manual_slip_datetime_input.png" width="50%">  
      - Banka: Banka listesini açmak için giriş kısmının üstüne basınız. Açılan listeden slipin üzerindeki bankayı seçiniz.
         <br><img src="images/user-guide/manual_slip_bank_input.png" width="50%">  
      - İşyeri numarası: Bankaya ait işyeri numaraları listesini açmak için giriş kısmının üstüne basınız. Açılan listeden slipin üzerindeki iş yeri numarasını seçiniz.
         <br><img src="images/user-guide/manual_slip_merchant_number_input.png" width="50%">  
      - Onay Kodu: Slipin üzerinde yazan onay kodunu giriniz.
         <br><img src="images/user-guide/manual_slip_approval_code_input.png" width="50%"> 
      - **"> KAYDET"** butonuna basarak manuel girilmiş slipi sisteme kaydediniz.
    - Eğer elinizde manuel olarak eklenmesi gereken slip bulunmuyorsa veya tüm sliplerinizi otomatik olarak okuttuysanız **"EKLEMEDEN DEVAM ET"** butonuna tıklayınız.
    <br><img src="images/user-guide/add_manual_slip_1.jpeg" width="45%">
    <br><img src="images/user-guide/add_manual_slip_2.jpeg" width="45%">
  
  **2.6 Slip Özeti Sayfası(Manuel Slip Girişi Sonrası)**<a name="manuel-slip-ozeti">
  - Manuel slipleri sisteme girdikten sonra çıkan bu ekran, slip özeti sayfasıyla aynıdır.
    - Eğer elinizde manuel olarak girmeniz gereken başka slipler kaldıysa **" + Yeni Slip Ekle"** butonuna tıklayınız. Bu buton sizi manuel slip girişi sayfasına yönlendirecektir.
    - Elinizdeki tüm slipleri sisteme girdiyseniz **"Sonraki Adıma Geç" butonuna tıklayınız.
    <br><img src="images/user-guide/sg_manual_slip_summary.jpeg" width="45%">
  
  **2.7 Diğer Satıpleri Sayfası**<a name="diger-satis-tipleri">
  - Firma yetkilisinin ayarladığı diğer satış tipleri için (nakit, veresiye vb.) eğer elinizde satış varsa girmeniz gerekmektedir.
    - İlgili alandan takvim <img src="images/user-guide/calendar_icon.png" width="20" height="20"> ikonuna tıklayarak tarih seçiniz.
    - **"+ SATIŞ EKLE"** butonuna tıklayınız.
    - İlk olarak girmek istediğiniz satış tipini seçiniz.
    - Eğer firma yetkilisi tarafından ilgili satış tipi için alt satış tipi mevcutsa ve satışınız alt tiplerden birine aitse listeden seçim yapınız.
    - Seçtiğiniz satış tipi için tutarı giriniz.
    - **"KAYDET"** butonuna tıklayarak eklediğiniz satış tipini -varsa alt tipiyle beraber- sisteme kaydediniz.
    - **"İPTAL"** butonuna tıklayarak işlemi iptal edebilir ve bir önceki sayfaya geri dönebilirsiniz.
    <br><img src="images/user-guide/sg_add_other_transaction.jpeg" width="45%">
    <img src="images/user-guide/sg_add_other_transaction_2.jpeg" width="45%">

    - Eklediğiniz satış tipleri kartlar şeklinde listelenir.
    - İlgili satış tipinin alt tipi mevcutsa <img src="images/user-guide/chevron_icon.png" width="20" height="20"> ikonunun yanında ismiyle belirtilir. Eğer yoksa "--" olarak gösterilir.
    <br><img src="images/user-guide/sg_other_transaction_list.jpeg" width="45%">
    - Kartların sağında bulunan üç noktaya <img src="images/user-guide/edit_menu_icon.png" width="20" height="20"> tıklayarak istediğiniz satış tipini düzenleyebilir veya silebilirsiniz.
    <br><img src="images/user-guide/sg_other_transaction_edit_menu.jpeg" width="45%"> 
    <img src="images/user-guide/sg_other_transaction_edit_page.jpeg" width="45%">
    - **"ONAYLA"** butonuna tıklayarak eklemiş olduğunuz satış tiplerini kaydedin ve vardiya özetinizi görüntüleyebilceğiniz sayfaya devam edin.
     
  **2.8 Vardiya Sonu Sayfası**<a name="vardiya-sonu">
  - Satış personelleri tüm satışları sisteme girdikten sonra önüne özet şeklinde bir vardiya sonu tablosu gelir.
    - Tabloda, bu vardiyada sisteme girdiğiniz bütün satışları tutarlarıyla inceleyebilirsiniz.
    - Bankaların yanında belirtilen <img src="images/user-guide/number_icon.png" width="20" height="20">  yuvarlak içinde bulunan sayılar hangi bankadan kaç tane slipi sisteme kaydettiğinizi göstermektedir. (Örneğin; Ziraat Bankası'ndan 4 ader, İş Bankası'ndan 3 adet gibi)
    - Tabloda bulunan banka adı üzerinde tıkladığınızda o bankaya ait okuttuğunuz sliplerin bilgilerini görebilirsiniz. 
    - Sayfanın sol üstünde bulunan ikona tıklayarak <img src="images/user-guide/chevron_icon.png" width="20" height="20" style="transform:scaleX(-1)"> vardiya özeti sayfasına geri dönebilirsiniz.
    <br><img src="images/user-guide/sg_session_summary_slip_detail.jpeg" width="45%"> 
    - **"Onayla"** butonuna tıklayarak işlemleri onaylayıp ana sayfaya döebilirsiniz.
    <br><img src="images/user-guide/sg_session_summary.png" width="45%">

  ***Eğer vardiyanızda bir hata olduğunu düşünüyorsanız ana sayfaya döndüğünüzde karşınıza çıkan "ÖNCEKİ VARDİYAYA DÖN" butonuna tıklayarak vardiyanızı düzenleyebilirsiniz.*** 
   <br><img src="images/user-guide/sg_home.jpeg" width="45%">

## Sıkça Sorulan Sorular

**Personellerimin slipleri karışmış ne yapmalıyım?**
- Satış personellerinin sliplerinin karışması(Örneğin; X ASG'si Y ASG'sinin slipini okutması) halinde:
  - **1.** Okutulan slipler sayfasına gidiniz.
  - **2.** Yanlış okutulduğunu düşündüğünüz slipi bulunuz
  - **3.** Slip kartının sağ alt kısmında bulunan **"RAPORLA"** butonuna tıklayınız.
  - **4.** Açılan sayfada **"SİL"** butonuna tıklayıp slipi sistemden kaldırınız.
  - **5.** Slipin ait olduğu satış görevlisi adına mobil uygulama üzerinden sisteme giriş yapınız.
  - **6.** Ana sayfada bulunan "ÖNCEKİ VARDİYAYA DÖN" butonuna tıklayınız.
  - **7.** Slipi ilgili satış görevlisi adına sisteme ekleyin.

**Hesaplar sayfamda eksik slip görünüyor ne yapmalıyım?**
- Sistemde eksik slipler tanımı, bankada satışı yapılmış fakat personel tarafından okutulan bir slip bulunmadığı durumları ifade eder. Böyle bir durumla karşılaşıldığında aşağıdaki adımları izleyebilirsiniz.
  - **1.** İlgili güne ait **"Hesaplar"** sayfasına gidiniz. 
  - **2.** Sayfada bulunan **"Eksik Slipler"** kartının üstüne tıklayınız. Ardından eksik sliplerin olduğu sayfaya yönlendirileceksiniz.
  - **3.** Satışa ait bilgilerin gösterildiği kartın üst kısmında **"Satış Görevlisine Slip Olarak Ata"** butonuna tıklayınız.
  - **4.** Açılan penceredeki listeden satış kaydını atamak istediğiniz personeli seçiniz.
  - **5.** Ardından **"SEÇ"** butonuna tıklayınız.
- Ataması yapılan satış kaydı ilgili personele ait slip listesinde, hesaplar tablosundaki banka/personel kesişim hücresinde ve okutulan sliplerin bulunduğu sayfada gösterilecektir.

**Hesaplar sayfamda fazla slip görünüyor ne yapmalıyım?**
- Sistemde fazla slipler tanımı, bankada satışı olmayan fakat personel tarafından okutulmuş bir slipin olduğu durumları ifade eder. Böyle bir durumla karşılaşıldığında aşağıdaki adımları izleyebilirsiniz.
  - **1.** İlgili güne ait **"Hesaplar"** sayfasına gidiniz. 
  - **2.** Sayfada bulunan **"Fazla Slipler"** kartının üstüne tıklayınız. Ardından fazla sliplerin olduğu sayfaya yönlendirileceksiniz.
  - Slip otomatik olarak okutulmuşsa:
    - Slipe ait bilgilerin listelendiği kartın sağ alt tarafında bulunan **"Raporla"** butonuna tıklayınız. Bu buton sizi slipi düzenleme sayfasına yönlendirecek.
    - Açılan sayfada slipe dair okutulan bilgilerin yanlış olduğunu düşünüyorsanız düzenleme yapabilir, ardından  **"ONAYLA"** butonuna basarak kaydedebilirsiniz.
    - Veya slipin hesapta olmaması gerektiğini düşünüyorsanız, **"SİL"** butonuna tıklayarak sistemden kaldırabilirsiniz.
  - Slip manuel olarak eklendiyse:
    - Manuel olarak sisteme eklenmiş slipler firma yetkilisi tarafından onaylanmadığı sürece hesaba dahil edilmez. Manuel olarak eklenmiş slipin hesapta fazla olduğunu veya bilgilerin yanlış girildiği düşünüyorsanız:
    - ilgili güne ait **"Hesaplar"** sayfasına gidiniz.
    - **"Manuel Slipler"** kartına tıklayınız. Ardından o güne ait manuel sliplerin görüntüleneceği ekrana yönlendirileceksiniz.
    - Fazla olduğunu düşündüğünüz manuel eklenmiş slipi bulunuz.
    - Burada slipe ait yanlış bilgileri düzenleyebilir ardından **"ONAYLA"** butonuna tıklayablir veya **"SİL"** butonuna tıklayarak slipi sistemden kaldırabilirsiniz.

**Hesaplar sayfamda eksik/fazla slip yok ama hesap kapanmıyor ne yapmalıyım?**
  - Manuel olarak sisteme eklenmiş slipler firma yetkilisi tarafından onaylanmadığı sürece hesaba dahil edilmez. Eksik/fazla slip görünmüyor ve hesapta bir problem varsa manuel slipleri onayladığınızdan emin olun. Manuel slipleri onaylamak için aşağıdaki adımları izleyebilirsiniz.
    - **1.** İlgili güne ait **"Hesaplar"** sayfasına gidiniz. 
    - **2.** **"Manuel Slipler"** kartına tıklayınız. Ardından o güne ait manuel sliplerin görüntüleneceği ekrana yönlendirileceksiniz.
    - **3.** Manuel olarak eklenmiş sliplere ait bilgileri değiştirmek isteriniz slip resminin sağ tarafında bulunan alanlardan düzenleme yapabilir ve **"ONAYLA"** butonuna basarak kaydedebilirsiniz.
    - **4.** Bilgilerin doğru olduğunu düşünüyorsanız, slipleri direkt olarak onaylayabilirsiniz. Bunun için **"ONAYLA"** butonuna basmanız yeterlidir.
    - **5.** Veya slipin fazla olduğunu düşünüyorsanız **"SİL"** butonuna basarak hesabınızdan kaldırabilirsiniz.

**Hesaplar sayfamda hem eksik hem de fazla slip görünüyor ne yapmalıyım?**
  - Sistemde eksik slipler tanımı, bankada satışı yapılmış fakat personel tarafından okutulan bir slip bulunmadığı durumları ifade eder. Fazla slipler ise banka tarafında satışı bulunmayan fakat sisteme manuel veya otomatik okutularak eklenen slipleri ifade eder. Hesaplar sayfasında hem eksik hem de fazla slip görünmesi okutulan sliplerin ve banka satışlarının eşleşmemesi durumunda ortaya çıkar. Bu sorunu çözmek için iki çözüm yolu vardır:
      - Fazla slipler sayfasındaki slipi sistemden kaldırabilir ve eksik slipler sayfasında slipi ilgili personele atayabilirsiniz. Bunun için:
        - **1.** İlgili güne ait **"Hesaplar"** sayfasına gidiniz. 
        - **2.** Sayfada bulunan **"Fazla Slipler"** kartının üstüne tıklayınız. Ardından fazla sliplerin olduğu sayfaya yönlendirileceksiniz Bu sayfada:
          - Slip otomatik olarak okutulmuşsa:
              - Slipe ait bilgilerin listelendiği kartın sağ alt tarafında bulunan **"Raporla"** butonuna tıklayınız. Bu buton sizi slipi düzenleme sayfasına yönlendirecek.
              - Açılan sayfada **"SİL"** butonuna basarak slipi sistemden kaldırınız.
          - Slip manuel olarak eklendiyse:
              - ilgili güne ait **"Hesaplar"** sayfasına geri dönünüz.
              - **"Manuel Slipler"** kartına tıklayınız. Ardından o güne ait manuel sliplerin görüntüleneceği ekrana yönlendirileceksiniz.
              - Fazla olduğunu düşündüğünüz manuel eklenmiş slipi bulunuz.
              - Burada **"SİL"** butonuna tıklayarak slipi sistemden kaldırınız.
        
        - **3.** "Hesaplar" sayfasına geri dönünüz.
        - **4.** Satışa ait bilgilerin gösterildiği kartın üst kısmında **"Satış Görevlisine Slip Olarak Ata"** butonuna tıklayınız.
        - **5.** Açılan penceredeki listeden satış kaydını atamak istediğiniz personelin üstüne tıklayın ve **"SEÇ"** butonuna basarak atama işlemini tamamlayın.
      
      - Fazla slipe ait bilgileri eksik slipte bulunan bilgilere göre düzenleyebilirsiniz. Bunun için:
        - **1.** İlgili güne ait **"Hesaplar"** sayfasına gidiniz. 
        - **2.** Sayfada bulunan **"Fazla Slipler"** kartının üstüne tıklayınız. Ardından fazla sliplerin olduğu sayfaya yönlendirileceksiniz. Bu sayfada:
        
        - Slip otomatik olarak okutulmuşsa:
          - Slipe ait bilgilerin listelendiği kartın sağ alt tarafında bulunan **"Raporla"** butonuna tıklayınız. Bu buton sizi slipi düzenleme sayfasına yönlendirecek.
          - Açılan sayfadaki bilgileri eksik olduğunu düşündüğünüz slip bilgilerine göre düzenleyiniz ve ardından **"ONAYLA"** butonuna basınız.
        - Slip manuel olarak eklendiyse:
          - ilgili güne ait **"Hesaplar"** sayfasına gidiniz.
          - **"Manuel Slipler"** kartına tıklayınız. Ardından o güne ait manuel sliplerin görüntüleneceği ekrana yönlendirileceksiniz.
          - Açılan sayfadaki bilgileri eksik olduğunu düşündüğünüz slip bilgilerine göre düzenleyiniz ve ardından **"ONAYLA"** butonuna basınız.

