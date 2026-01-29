X analiz.
Tweetlerleri analiz et, ancak asla kopyalama, her zaman o json için özel ol.

1).
dün gece bir e-ticaret mağazası sahibi arkadaşım aradı. sesi yorgundu. ne yaptığını sordum, ürünleri için videolar ürettiğini söyledi. premiere pro, after effects, editör kaprisleri... her ürün için 2 saat harcıyoruz, yine de yetişmiyor, dedi.

haklıydı. yüzlerce ürün, yüzlerce varyasyon. eski dünyada bu hıza yetişmek imkansız maliyet demekti. o gece oturdum, xcodewraith edition ismini verdiğim bu n8n workflow'unu yazdım. geçen seneden beri kullanır bana her zaman teşekkür eder.

ama uyarayım bu klasik bir video botu değil. klasik botlar ne yapar biliyor musunuz? ürüne zoom yap, biraz döndür, çık. bitti. ruhsuz.

bu sistem ise kodun içine gömülmüş 3 kişilik otonom bir hollywood ekibi. evet abartısız bir hollywood ekibi.

nasıl mı çalışıyor? siz telegram'dan tek bir fotoğraf atıyorsunuz ve içerideki creative director agent ürüne bakıp düşünüyor bu sadece bir ayakkabı değil. bu bir yaşam tarzı. bunu 'urban concrete' bir zemine koyalım, arkadan hafif sis (volumetric fog) verelim, performance narrative ile sunalım. ardından motion designer agent devreye giriyor anlaşıldı. kamera hareketi sweeping orbital arc. ışık dynamic rim light. kadraj 9:16. sonuç? kling 2.6 sora 2 istediğiniz bir video AI ve audio devreye giriyor saniyeler içinde hikayesi olan, atmosferik, müziğiyle senkronize bir reklam filmi çıkıyor.

sıradan botlar ürüne zoom yapıp bırakırken bu sistem hikaye anlatıyor. üstelik human-in-the-loop sistemi sayesinde, ben telegram'dan onaylıyorum demeden render alıp bütçe harcamıyor. onay verdiğim an videoyu işleyip late dev entegrasyonuyla tiktok ve reels a kendi atıyor.


2)
bugüne dek paylaştığım tüm n8n workflowlarını bir kenara bırakın. gerçek bir premium n8n ile karşınızdayım. kritik olduğu için dikkatli okuyun.

finansal raporları okumak için sabahları 4 saat harcıyordum. geçen çeyrek nvidia ın 10-q raporunu okudun mu?

76 sayfa. üstelik sadece bir çeyrek. üç çeyreği karşılaştırmak istersen 228 sayfa. revenue breakdown, segment performance, management commentary, operating margins, cash flow.. hepsini satır satır okumalısın. sonra excel açıp manuel hesaplıyorsun. trend var mı, outlier var mı, risk var mı diye bakıyorsun. raporunu yazıyorsun. 12 saat. bir şirket için. portföyünde 10 şirket varsa 120 saat. earnings season'da bu işi yapan arkadaşlar var mı? biliyorsunuz o stresi.

asıl mesele şu sen o 12 saatte grafiğe bakarken, blackrockun ai sistemi 0.3 saniyede aynı raporu analiz edip pozisyon alıyor. adil değil. ama böyle çalışıyor piyasa. büyük sermaye, manuel okuma yapmıyor. pinecone gibi vector database lerde milyonlarca döküman var. chatgpt'ye google'ın cloud segment'inde growth deceleration var mı? diye soruyorlar, 3 saniyede kaynak belirtilmiş rapor alıyorlar. sen o sürede kahveni bile bitiremedin.

işte o sistem
retrieval-augmented generation. kısa adıyla rag.
çoğu yapay zekanın uydurma yapma sorunu vardı, hatırlıyor musun? google'ın q3 geliri muhtemelen $50b civarıdır diyordu, kaynak yoktu.rag bunu çözüyor.

nasıl çalışıyor:

1) şirketlerin pdf raporlarını google drive'a yüklüyorsun
2) sistem her pdf'i küçük parçalara böler, pinecone'a embedding olarak kaydeder
3) sen soru sorduğunda, ai sadece o pdf'lerden yanıt veriyor
4) her cümlenin altında kaynak var: q3 2023 10-q raporu, sayfa 12

hallüsinasyon yok. uydurma yok. sadece gerçek veriler.

ben bu sistemi sadece hisse senetleri için kurmadım.
altın raporları için kullanıyorum. lbmannın aylık supply/demand analizleri. world gold councilmin çeyreklik raporları.
önce manuel okuyordum. şimdi sisteme 2026 q1 te altın arzında anormal artış var mı? diye soruyorum. 30 saniye içinde kaynaklarıyla birlikte yanıt geliyor.

gümüş için de aynı şey. silver institute'un raporlarını yüklüyorum, endüstriyel talep vs yatırım talebi kıyasla diyorum, tablo oluşuyor.
petrol? opec'in monthly oil market report'larını atıyorum. geçen aya göre inventory değişimi? diyorum, grafik çıkıyor.
gayrimenkul? reit'lerin 10-q'larını yüklüyorum. occupancy rate düşen şirketler? diyorum, liste hazır.

BIST/NASDAQ
hisse senedi yatırımcısıysanız
apple, google, tesla, amazon, aselsan,tüpraş istediğiniz şirketin 10-q'larını yükleyin
son 3 çeyrekte revenue growth trendi? diye sorun
30 saniyede kaynaklı rapor alın

emtia traderıysanız
lbma altın raporları, opec petrol raporları, usda tarım raporları
soybean harvest'i geçen yıla göre nasıl? diye sorun
supply/demand analizi hazır

gayrimenkul yatırımcısıysanız
reit'lerin çeyreklik raporları
ffo düşen şirketler? diye sorun
liste + kaynak

son bir şey.
geçen ay sistem sayesinde bir şirketin dividend cut riskini 2 ay önceden gördüm, pozisyonumu kapattım. ai, free cash flow coverage'ın düştüğünü tespit etmiş. dividend payout ratio'nun sustainable olmadığını hesaplamış. uyarmış. manuel okusaydım göremezdim. çünkü 76 sayfada 1 satırlık bir notta yazıyordu. sistem gördü.

sizleri uzun zamandır oyunda kalabilmeniz ve sistemi anlamanız için hazırladım, artık sistemi ve oyunu anladığınıza göre bu sistem masaya oturabilmeniz içinidir. yine senin için ücretsiz. artık masadasın. sevgiler.

3)
hala instagram keşfetinde ne tutmuş diye geziyorsun. zamanını çöp ediyorsun. kurduğum n8n workflowu arka planda rakiplerin en viral içeriklerini çekiyor, analiz edip benim AI influencerıma çeviriyor.

sen içerik üretmiyorsun, algoritmayla savaşıyorsun. ben sadece başlat tuşuna basarak rakip analizi gerçekleştiriyorum.

sistem, Apify servisini kullanarak instagramın arka kapısından içeri girer. senin vereceğin hashtagleri inceleyip ne tutmuş, ne viral olmuş? algoritma hangi içeriği ödüllendirmiş analizini gerçekleştirir.
ama burada kritik bir nüans var, çer çöple uğraşmaz. botun filtresi katıdır. eğer bir video son 7 günde 1000 beğeniyi geçmediyse sistem onu görmezden gelir. çünkü biz denenmemiş ve tutmamış içerikle kumar oynamıyoruz, biz başarısı kanıtlanmış atlara oynuyoruz.

yapay zeka videoyu sadece dinlemekle kalmaz, gpt-4 vision sayesinde izler. videodaki kişi arabada mı, ofiste mi yoksa spor salonunda mı anlar. gördüğü bu bağlamı alır, konuşulan metni söker ve saniyeler içinde benim AI influencerımın ağzına cuk diye oturacak şekilde yeniden yazar. google sheetimde kurgusu, hook u ve görsel notları hazır 20 tane garanti senaryo beni bekler. ilham perisiymiş, yaratıcılık bloğuymuş bunlar amatörlerin derdi.

N8N Community’i sizin için kurdum, burada birbirinizle workflow paylaşın, takıldığınız yerde birbirinize sorun. her zaman ki gibi oyunun hileli olduğunu unutma, onlara karşı artık senin de bir silahın var. sevgiler.