# Dikte sürümleri

Bu depo yalnızca **Dikte.exe** sürümlerini barındırır. Dikte, açılışta buradaki son sürüme bakar ve yenisi varsa kendini günceller.

En son sürüm: [Releases](../../releases/latest)

Her sürümde şu dosyalar bulunur:

- `Dikte.exe`: program
- `Dikte.exe.sha256`: dosyanın SHA-256 özeti (program indirdiği dosyayı bununla doğrular)
- `Dikte.exe.sig`: yayıncının Ed25519 imzası (açık anahtar `imza_acik_anahtar.txt` ve programın içinde; imzası tutmayan güncelleme kurulmaz)
