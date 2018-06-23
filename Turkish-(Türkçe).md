# İçindekiler
1.-----------[Başlarken](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#ba%C5%9Flarken)<br>
1.1---------[Kurulum](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#kurulum)<br>
1.2.-------[Package Control ile Kurulum](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#package-control-ile-kurulum)<br>
1.3.-------[Manuel Kurulum](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#manuel-kurulum)<br>
2.---------[Kullanılabilir Araçlar](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#kullan%C4%B1labilir-ara%C3%A7lar)<br>
2.1.-------[Otomatik Tamamlama](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#otomatik-tamamlama)<br>
2.2.-------[Şablonlar](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#%C5%9Eablonlar)<br>
2.2.1.-----[Sekme Örgüsü](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#sekme-%C3%96rg%C3%BCs%C3%BC)<br>
2.2.2.-----[Parça Düzeni](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#par%C3%A7a-d%C3%BCzeni)<br>
2.2.3.-----[Dizem Düzeni](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#dizem-d%C3%BCzeni)<br>

# Başlarken

devebkit Sublime Text pluginini kullanmak için tek ihtiyacınız olan sisteminizde kurulu bir Sublime Text.

## Kurulum

### Package Control ile Kurulum

Sublime Text'de eklenti paketlerini yönetmek için Package Control adında bir servisten yararlanıyoruz. devebkit'i de Yakında Package Control ile kurabileceksiniz.

### Manuel Kurulum

Preferences > Browse Packages menü seçeneği ile paketlerin bulunduğu klasörü açın.

**Seçenek 1 -** Bu depoyu klasör içine klonlayın.

**Seçenek 2 -** Bu depoyu .zip olarak indirip arşiv içeriğini klasörün içine çıkartın.

# Kullanılabilir Araçlar

## Otomatik Tamamlama

devebkit şuanda deveb'in terimlerini otomatik olarak tamamlayabiliyor. Örneğin *<div dgnl* yazıp <kbd>TAB</kbd>'a bastığınızda *dgnl*'i *data-gnl* olarak değiştirecektir.

## Şablonlar

devebkit, deveb'in sahip olduğu bazı özelliklerin şablonunu oluşturmanızda size yardımcı olabilir. Bu özellikler şuanlık *Parça Düzeni*, *Dizem Düzeni* ve *Sekme Örgüsü* ile sınırlı. Ancak ileride tüm özellikleri desteklemek için çalışıyoruz.

devebkit'in şablon tamamlamalarını tanıyabilmesi için bir ön ek kullanıyoruz. **deveb** ya da **dvb** her ikisi de geçerli ön ekler. Şablonları oluştururken kullanacağımız parametreleri de . (nokta) ile ayırıyoruz. Her bir şablon için detaylı örneklendirmeler bulabileceksiniz.

| ADI          | SÖZ DİZİMİ                | PARAMETRELER                                                               |
|--------------|---------------------------|----------------------------------------------------------------------------|
| Sekme Örgüsü | deveb.sekme[param1]       | **param1:** Sekme Sayısı (varsayılan=1)                                    |
| Parça Düzeni | deveb.[param1]\(.param2)  | **param1\*:** Parça Sayısı <br> **param2:** HTML Elementi (varsayılan=div) |
| Dizem Düzeni | deveb.[param1]r\(.param2) | **param1\*:** Tekrar Limiti <br> **param2:** Tekrar Sayısı (varsayılan=3)  |
<h6>
1. Köşeli parantez [] içindeki parametreler olması gereken, parantez içindeki () parametreler ise opsiyonel olanlardır.<br>
2. Yıldız içeren parametreler tanımlanması zorunlu olan, diğerleri ise opsiyonel parametrelerdir.
</h6>

### Sekme Örgüsü

deveb ile sekme yapısı oluşturmak çok kolay, devebkit ile daha da kolay. Devebkit ile sekme oluşturduğunuzda her sekme grubuna eşsiz bir ID tanımlayarak sekmelerin birbiri ile çakışmasını engeller.

**Kullanımı**

*deveb.sekme* yazdığınız zaman devebkit size tek sekmelik bir sekme örgüsü oluşturacaktır. Tekrar hatırlayalım, ön ek aynı zamanda *dvb* de olabiliyordu. Yani *dvb.sekme* de doğru kullanım olacaktır. Eğer daha fazla sekmeli bir örgü oluşturmak istiyorsak *dvb.sekme[sekme_sayısı]* şeklinde kullanabiliriz. Örnek vermek gerekirse *dvb.sekme10* yazıp <kbd>TAB</kbd>'a bastığımızda devebkit bizim için on sekmeye sahip bir sekme örgüsü oluşturacaktır.

**Doğru Kullanımlar**

dvb.sekme<br>
dvb.sekme4<br>
deveb.sekme<br>
deveb.sekme4<br>

**Yanlış Kullanımlar**

dvb.5sekme<br>
deveb.5sekme<br>
dvb.sekme.4<br>
deveb.sekme.4<br>


### Parça Düzeni

Parça düzeni deveb'in en kullanışlı özelliklerinden biri. Şuanda tam olarak tüm özelliklerini destekleyemesek de sizi büyük ölçüde hızlandıracak parça düzeni şablonumuz da mevcut.

**Kullanımı**

deveb.[param1]\(.param2) söz dizimi ile kullanıyoruz. param1, düzenin kaç parçadan oluşacağını ve bu parçaların ne kadar alan kaplayacağını belirtmek için; param2'de düzeni hangi html elemanı için oluşturduğumuzu belirtmek için kullanılır. Detaylandıralım.

**deveb.5-2** şeklinde kullanıp <kbd>TAB</kbd> tuşuna basarsak eğer bizim için toplam 7 birimlik alan oluşturup onu da iki parçaya bölecek ve ilk parça 5 birimlik yer, ikinci parça ise iki birimlik yer kaplayacaktır. Bu alanlar 'div' etiketi ile oluşturulacaktır, çünkü varsayılan olarak div etiketi tanımlı ve biz aksini söylemedik. eğer **deveb.5-2.img** şeklinde kullanır ve param2'yi img olarak tanımlarsak aynı yapıyı img etiketlerini kullanarak oluşturacaktır. Şuanlık tüm etiketler desteklenemiyor, desteklenmesini istediğiniz etiketleri issue sayfasından bildirmekten çekinmeyin!

Dikkat etmeniz gereken iki husus var.

1. Belirtilen parça birimlerinin toplamı 24'den fazla olamaz (deveb'in standartı). Eğer olursa herhangi bir çıktı alamazsınız.
2. Eğer 5 birimlik alan oluşturup içinde de 5 birimlik alanın tamamını kullanan bir etiket oluşturmak istiyorsanız doğru kullanım **dvb.5-** olacaktır. **dvb.5** yanlış kullanımdır.

**Desteklenen Etiketler:** div, img

**Doğru Kullanımlar**

dvb.5-<br>
dvb.5-2<br>
dvb.5-2-3-5-7<br>
dvb.1-1-1-1-1-1-1-1-1-1-1<br>
dvb.5-.img<br>
dvb.5-2.img<br>
dvb.5-2-3-5-7.img<br>
dvb.1-1-1-1-1-1-1-1-1-1-1.img<br>

deveb.5-<br>
deveb.5-2<br>
deveb.5-2-3-5-7<br>
deveb.1-1-1-1-1-1-1-1-1-1-1<br>
deveb.5-.img<br>
deveb.5-2.img<br>
deveb.5-2-3-5-7.img<br>
deveb.1-1-1-1-1-1-1-1-1-1-1.img<br>

**Yanlış Kullanımlar**

dvb.5<br>
dvb.img.5<br>
dvb.img.5-<br>
dvb.24-5<br>

deveb.5<br>
deveb.img.5<br>
deveb.img.5-<br>
deveb.24-5

### Dizem Düzeni

Dizem düzenini de şuanlık sadece div etiketinde destekleyebiliyoruz :(

**Kullanımı**

**deveb.[param1]\(.param2)** söz dizimi ile kullanılabilir. **param1** tanımlanmak zorundayken **param2** opsiyoneldir. Bir örnek üzerinden anlatalım. **deveb.5r.10** yazdığımız zaman bir satırda 5 tane olacak şekilde 10 adet div oluşturur. Eğer param2'yi yani örnekteki **10**u tanımlamazsak 3 adet div oluşturacaktır. Varsayılan değer üçtür. Dikkat edilmesi gereken husus ilk parametre 24'ten büyük olamaz, ikinci parametre için bir kısıtlama yoktur.

**Doğru Kullanımlar**

dvb.5r <br>
dvb.5r.10 <br>
deveb.5r <br>
deveb.5r.10 <br>

**Yanlış Kullanımlar**

dvb.25r <br>
dvb.10.5r <br>
deveb.25r <br>
deveb.10.5r <br>