# konsey

Claude Code için küçük bir karar konseyi. Bir fikri, planı ya da iki seçenek arasındaki kararı `/konsey` ile veriyorsun. Dört danışman fikre birbirinden habersiz bakıyor, bir hakim de bunları okuyup tek bir karar çıkarıyor: **BUILD**, **FIX FIRST** ya da **KILL**. Kararla birlikte en büyük riski ve kod yazmadan önce yapılabilecek 10 dakikalık bir testi de veriyor. Sonuç wiki'deki bir log dosyasına yazılıyor, böylece aynı fikir tekrar geldiğinde önceki karar da masada oluyor.

Ben bunu projelerimden hangisine zaman ayıracağıma karar verirken kullanıyorum.

**Durum:** küçük, kişisel bir deney. Repoda `/konsey` skill'i (`skills/konsey/SKILL.md`), beş ajan tanımı (`agents/`) ve boş bir karar günlüğü şablonu (`wiki/konsey.md`) var; kod, test ya da CI yok. Hepsi Markdown prompt'tur. Ayrıntılı sınırlar aşağıda, "Bilinen eksikler" bölümünde.

## Kim ne yapıyor

| Ajan | Görevi | Araçları |
|---|---|---|
| Savunucu | Fikrin lehine söylenebilecek en güçlü ve dürüst argümanı kurar | Read |
| Şüpheci | Fikri öldürmeye çalışır: aynısını yapan proje, rakip, kör nokta | WebSearch, WebFetch |
| İşveren | İşe alım yapan biri gözüyle bakar: bu repo mülakata çağırtır mı? | WebSearch, WebFetch |
| Uygulayıcı | Repoyu okuyup işi saate ve teknik riske çevirir | Read, Grep, Glob |
| Hakim | Dördünü okur, oy saymaz, kanıtı tartar ve tek karar verir | Read |

Orkestratör (skill'in kendisi) önce tarafsız bir brief yazıyor. Kullanıcının heyecanını, kendini övmesini, "bence çok iyi olur" tarzı yönlendirmeyi siliyor. Danışmanlar senin ne duymak istediğini bilmesin diye. Dördü de aynı brief'i alıyor ve birbirlerinin cevabını görmüyor.

## Kurulum

1. `skills/konsey/` klasörünü `~/.claude/skills/` altına kopyala.
2. `agents/*.md` dosyalarını `~/.claude/agents/` altına kopyala.
3. `skills/konsey/SKILL.md` içindeki `<WIKI_ROOT>` yerine kendi not klasörünün yolunu yaz.
4. O klasörde şunlar olsun:
   - `wiki/overview.md`: kim olduğun, hedeflerin (ne tür bir iş ya da pazar), haftada kaç saat ayırabildiğin. Brief'teki kişisel bilgilerin hepsi buradan geliyor, orkestratör hiçbir şeyi tahmin etmiyor.
   - `wiki/konsey.md`: bu repodaki boş şablonla başlayabilirsin.
   - `wiki/log.md`: her karar için tek satırlık kayıt buraya düşüyor.

Sonra Claude Code'da:

```
/konsey Match-3 oyunuma online 1v1 modu eklemek
```

Skill sadece sen `/konsey` yazınca çalışıyor (`disable-model-invocation: true`). Kendiliğinden devreye girmiyor.

## Çıktı

```
**Karar:** FIX FIRST
**Gerekçe:** ...
**En büyük risk:** ...
**10 dakikalık test:** ...
**BUILD'e çeviren değişiklik:** ...
**Kararı ne değiştirir:** ...
```

"BUILD'e çeviren değişiklik" senin yapabileceğin bir adım. "Kararı ne değiştirir" ise senin elinde olmayan dış bir kanıt. İlk denemelerde hakim bu ikisini karıştırıyordu, o yüzden ayrı alanlara böldüm.

## Bilinen eksikler

- Şimdiye kadar birkaç gerçek vakada denedim. BUILD hiç çıkmadı. Hakim fazla mı sert yoksa fikirler mi zayıftı, bilmiyorum; iyi olduğu belli bir fikirle pozitif kontrol daha yapmadım.
- Brief'te önceki kararlar geçince konsey onlara uyma eğiliminde olabilir. Henüz izliyorum.
- Prompt'lar İngilizce, ajanlar da brief hangi dildeyse o dilde cevap veriyor. Ama danışmanların son satırları ve hakimin alan adları Türkçe sabit.

Fikir, "idea roast council" denen danışman kurulu kurgusundan geliyor. Prompt'ları kendim yazdım.

## Lisans

MIT, bkz. [LICENSE](LICENSE).
