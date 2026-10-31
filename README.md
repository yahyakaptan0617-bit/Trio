# Trio &nbsp;&nbsp;&nbsp;[![Discord](https://img.shields.io/discord/1020905149037813862?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.triodocs.org)

## Giriş

Trio, OpenAPS algoritmasını temel alan ve [Trio'ya özel uyarlamalar](https://github.com/nightscout/trio-oref) içeren, iOS için açık kaynaklı bir otomatik insülin dozlama (OS-AID) sistemidir.

Trio, #WeAreNotWaiting diyabet topluluğunun yıllara yayılan çalışmalarının üzerine kuruludur. Bu geniş çalışma birikiminden doğmuş olan Trio, bugün Nightscout Vakfı'nın destek ve katkısıyla bağımsız bir açık kaynak proje olarak geliştirilmektedir. O günden bu yana çok sayıda geliştiricinin önemli katkılarıyla pek çok yeni özellik ve iyileştirme kazanmıştır.

Kökleri, Ivan Valkou'nun [FreeAPS X](https://github.com/ivalkou/freeaps) projesine, yani [OpenAPS algoritmasının](https://github.com/openaps/oref0) bir iPhone uygulamasına uzanır. Ayrıca sonraki topluluk geliştirmelerine (daha sonra iAPS adıyla bilinen), iOS üzerinde AID sistemleri kurmaya yarayan [LoopKit](https://github.com/LoopKit) araç setine ve OS-AID katkıcı topluluğunun geliştirdiği geniş bir açık kaynak pompa ve CGM sürücüleri kümesine dayanır.

Trio, hem iOS hem de Android üzerindeki daha geniş açık kaynak AID ekosistemiyle yakın iş birliği içinde geliştirilmektedir. Proje yalnızca Trio'yu inşa etmeyi değil, daha güçlü ve daha erişilebilir OS-AID çözümleri için topluluklar, platformlar ve katkıcı grupları arasında iş birliğini mümkün kılmayı da hedefler.

Buna paralel olarak Trio katkıcıları, açık kaynak AID'nin sınırlarını zorlamak amacıyla araştırmacılar ve sağlık profesyonelleriyle de aktif iş birliği yürütmektedir.

Trio, açık kaynak diyabet ekosistemindeki geliştiricilerin, test edenlerin, dokümantasyon yazarlarının, çevirmenlerin ve topluluk üyelerinin katkılarıyla gelişmeye devam etmektedir.

### Misyon

Trio'nun amacı, açık kaynak otomatik insülin dozlamayı, öğrenmeye istekli diyabetli kişiler için daha güvenli ve daha erişilebilir kılmaktır. Bu kişiler arasında deneyimli kullanıcılar ve sağlık profesyonelleri tarafından desteklenenler de vardır. Aynı zamanda projeyi inşa eden ve geliştiren deneyimli kullanıcılara ve katkıcılara destek vermeyi sürdürür.

### Hedef Kitle

Bugün Trio öncelikle şu kişilere hizmet etmektedir:
- Deneyimli kullanıcı olan ve ince ayar yapabileceği, yüksek derecede yapılandırılabilir bir sistem isteyen diyabetli kişiler (PwD)
- Glikoz kontrolü zaten iyi olan ve günlük müdahaleyi daha az gerektiren bir sistem isteyen PwD
- Ticari sistemlerden gelen ve açık kaynak AID'yi topluluk desteği, savunuculuk ve sosyal kanallar aracılığıyla keşfeden PwD
- Trio'yu deneyimli kullanıcıların veya sağlık profesyonellerinin desteğiyle öğrenen PwD

### Yön

Trio, zaman içinde öğrenmeye istekli **her** diyabetli kişi için güvenli şekilde çalışmayı hedeflerken, projeyi ve OS-AID ekosistemini bir bütün olarak şekillendiren ve geliştiren deneyimli kullanıcıları, "süper kullanıcıları" ve katkıcıları da yanında taşımaya devam eder.

---

## Bu repoyu indirmek için:

İndirme betiğini kullanabilir ya da her komutu elle çalıştırabilirsin.

### İndirme Betiği:

Aşağıdaki betiği kopyalayıp Terminal'de çalıştırırsan, Trio'yu indirme ve kurma adımlarında sana rehberlik eder. Betik hakkında daha fazla bilgiye [buradan](https://triodocs.org/install/build/mac/build/) ulaşabilirsin.

```
/bin/bash -c "$(curl -fsSL \
  https://raw.githubusercontent.com/loopandlearn/lnl-scripts/main/TrioBuildSelectScript.sh)"
```

### Komut Satırı Arayüzü (CLI):

Terminal'de indirmeyi yapmak istediğin klasöre `cd` ile geç, aşağıdaki komutta `<branch>` yerine indirmek istediğin branch'i yaz (örn. `dev`) ve `return` tuşuna bas.

```
git clone --branch=<branch> --recurse-submodules https://github.com/nightscout/Trio.git && cd Trio
```

Apple Developer ID'ni (`123A4BCDE5` gibi bir değer) içeren bir ConfigOverride.xcconfig dosyası oluştur. Bu, Xcode'daki build hedeflerinin imzalanmasını otomatikleştirir:

Aşağıdaki komutu kopyala ve Terminal'de çalıştırmadan önce `xxxxxxxxxx` yerine kendi Apple Developer ID'ni yaz.

```
echo 'DEVELOPER_TEAM = xxxxxxxxxx' > ConfigOverride.xcconfig
```

Ardından Xcode'u aç ve Trio uygulamasını build et:

```
xed .
```

### Bu fork'tan hızlı build (tek komut):

Xcode kurulu bir Mac gerekir. Çalıştırmadan önce `xxxxxxxxxx` yerine kendi Apple Developer ID'ni yaz.

```
git clone --branch=main --recurse-submodules https://github.com/yahyakaptan0617-bit/Trio.git && cd Trio && echo 'DEVELOPER_TEAM = xxxxxxxxxx' > ConfigOverride.xcconfig && xed .
```

---

## Xcode kullanmadan doğrudan GitHub'da build almak için:

**Talimatlar**:

- **`main`** branch için:  
   https://github.com/nightscout/Trio/blob/main/fastlane/testflight.md
- **`dev`** branch için:
  https://github.com/nightscout/Trio/blob/dev/fastlane/testflight.md

**Daha ayrıntılı** talimatlar:

- https://triodocs.org/install/build/browser/browser-build-overview/

---

## Lütfen şunu anla: Trio

- meraklılar tarafından geliştirilen ve kullanım sorumluluğu kullanıcıya ait olan açık kaynaklı bir sistemdir
- tedavi için CE veya FDA onaylı değildir.

## Dokümantasyon

- [Trio dokümantasyonu](https://triodocs.org/)
- [OpenAPS dokümantasyonu](https://openaps.readthedocs.io/en/latest/)
- [Crowdin](https://crowdin.triodocs.org/), Trio uygulamasının **çeviri** ve yerelleştirme çalışmalarını yönetmek için kullandığımız ortak çalışma platformudur.
- [Loop lokalise](https://loopkit.github.io/loopdocs/faqs/app-translation/#code-translation), paylaşılan pompa yöneticilerinin, CGM yöneticilerinin ve servislerin çevirilerini ve yerelleştirmelerini yönetmek için kullanılan ortak çalışma platformudur.

## Destek

- [Trio Facebook Grubu](https://facebook.triodocs.org/)
- [Loop and Learn Facebook Grubu](https://m.facebook.com/groups/LOOPandLEARN/)
- [Looped Facebook Grubu](https://m.facebook.com/groups/TheLoopedGroup/)

Sorular veya katkılar için lütfen [Discord sunucumuza](https://discord.triodocs.org) katıl.
