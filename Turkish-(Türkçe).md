# İçindekiler

1.---------[Kurulum](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#kurulum)<br>
1.1.-------[Package Control ile Kurulum](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#package-control-ile-kurulum)<br>
1.2.-------[Manuel Kurulum](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#manuel-kurulum)<br>
2.---------[Kullanılabilir Araçlar](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#kullan%C4%B1labilir-ara%C3%A7lar)<br>
2.1.-------[Otomatik Tamamlama](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#otomatik-tamamlama)<br>
2.2.-------[Şablonlar](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#%C5%9Eablonlar)<br>
2.2.1.-----[Sekme Örgüsü](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#sekme-%C3%96rg%C3%BCs%C3%BC)<br>

# Kurulum

## Package Control ile Kurulum

Sublime Text'de eklenti paketlerini yönetmek için Package Control adında bir servisten yararlanıyoruz. devebkit'i de Yakında Package Control ile kurabileceksiniz.

## Manuel Kurulum

Preferences > Browse Packages menü seçeneği ile paketlerin bulunduğu klasörü açın.

**Seçenek 1 -** Bu depoyu klasör içine klonlayın.

**Seçenek 2 -** Bu depoyu .zip olarak indirip arşiv içeriğini klasörün içine çıkartın.

# Kullanılabilir Araçlar

## Otomatik Tamamlama

devebkit şuanda deveb'in terimlerini otomatik olarak tamamlayabiliyor. Örneğin *<div dgnl* yazıp <kbd>TAB</kbd>'a bastığınızda *dgnl*'i *data-gnl* olarak değiştirecektir.

## Şablonlar

devebkit, deveb'in sahip olduğu bazı özelliklerin şablonunu oluşturmanızda size yardımcı olabilir. Bu özellikler şuanlık *Parça Düzeni*, *Dizem Düzeni* ve *Sekme Örgüsü* ile sınırlı. Ancak ileride tüm özellikleri desteklemek için çalışıyoruz.

devebkit'in şablon tamamlamalarını tanıyabilmesi için bir ön ek kullanıyoruz. **deveb** ya da **dvb** her ikisi de geçerli ön ekler. Şablonları oluştururken kullanacağımız parametreleri de . (nokta) ile ayırıyoruz. Her bir şablon için detaylı örneklendirmeler bulabileceksiniz.

| ADI          | SÖZ DİZİMİ              | PARAMETRELER                                                 |
|--------------|-------------------------|--------------------------------------------------------------|
| Sekme Örgüsü | deveb.sekme[param1]     | **param1:** Sekme Sayısı (varsayılan=1)                          |
| Parça Düzeni | deveb.[param1]\(.param2) | **param1\*:** Parça Sayısı <br> **param2:** HTML Elementi (varsayılan=div) |
| Dizem Düzeni | deveb.[param1]\(.param2) | **param1\*:** Tekrar Limiti <br> **param2:** Tekrar Sayısı                 |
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