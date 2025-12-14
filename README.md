JSEngine

JSEngine, Deniz Studios tarafından geliştirilen, deneysel, yüksek performanslı bir oyun motorudur.
Motor, özel dosya formatları, modüler paket sistemi (JSP) ve Physics Engine entegrasyonu ile profesyonel projeler için tasarlanmıştır.

Bu repo, motorun:

Çekirdeğini

Dosya formatlarını

Paket sistemini

Physics simülasyon altyapısını

Güvenlik ve imza kontrollerini

EXE ve PyInstaller metadata yönetimini

Lisans ve NOTICE belgelerini

tamamen kapsar.

🚀 Amaç ve Hedefler

Kendi dosya formatlarına sahip bir motor altyapısı oluşturmak.

Açık kaynak ama marka korumalı bir yapı sağlamak.

Topluluk katkısına açık, kontrollü bir ekosistem kurmak.

2D ve 3D projelerde esnek framework sağlamak.

Dosya imza ve versiyon sistemi ile veri bütünlüğünü garanti etmek.

EXE ve assetler için güvenlik kontrolleri yapmak.

Paket güncelleme ve bağımlılık yönetimini standartlaştırmak.

Physics simülasyonu, shader, sound ve UI sistemlerini entegre etmek.

CLI ve GUI üzerinden paket yönetimini sağlamak.

Uzun vadeli proje yönetimi ve versiyonlama için metadata sistemi kurmak.

📁 Özel Dosya Formatları

JSEngine, GitHub’da nadir görülen özel dosya formatları kullanır.
Bu formatlar sadece JSEngine tarafından yorumlanır, tarayıcı veya standart editorlerde çalışmaz.

Uzantı	TYPE	Açıklama
.jsasset	ASSET	Model, shader, ses, sahne parçası
.jsconf	CONFIG	Engine veya proje ayarları
.physx	PHYSX	PhysX collider ve rigid body presetleri
.jsimage	IMAGE	PNG tabanlı image, engine metadata içerir
.jsel	LICENSE	Lisans / config formatı
.jseb	BINARY	Binary paketler
.jsen	NOTICE	Telif hakkı / uyarılar
.jsebd	BADGE	Rozet ve sertifika bilgisi
.jses	SCENE	Scene verisi
.jser	README	Engine README
🔹 Dosya Format Kuralları
1. JSEFILE Header

Tüm dosyalar zorunlu bir header taşır:

JSEFILE
VERSION 1


İlk satır: JSEFILE

İkinci satır: VERSION 1

Eğer bu header yoksa dosya geçersiz sayılır ve engine tarafından parse edilmez.

2. TYPE Başlığı

Dosya tipi header’dan sonra gelir:

TYPE ASSET


.jsasset → Model, shader, ses, sahne

.jsconf → Config dosyası

.physx → PhysX collider ve rigid body presetleri

.jsimage → PNG tabanlı image asset

3. Uzun Örnek Dosya Başlangıçları

.jsasset örneği:

JSEFILE
VERSION 1
TYPE ASSET
[Binary data starts here]
ID=asset_0001
NAME=hero_model
TYPE=model
FORMAT=FBX
SIZE=24576
CHECKSUM=AB12CD34EF56


.jsconf örneği:

JSEFILE
VERSION 1
TYPE CONFIG
engine_name=JSEngine
engine_version=1.0.0
author=Deniz Studios
enable_physics=true
physics_backend=PhysX
asset_cache=./Assets
scene_cache=./Scenes
max_texture_size=8192
default_shader=standard
log_level=debug
allow_unsigned_packages=false
package_repo=https://packages.engine.js.org
default_scene=main_scene
ui_theme=dark
max_framerate=144
enable_vsync=true
shader_cache=true
texture_compression=ASTC
sound_quality=high
network_enabled=true
max_players=32
ai_enabled=true
terrain_enabled=true
particle_system_enabled=true


.physx örneği:

JSEFILE
VERSION 1
TYPE PHYSX
collider=cube
material=metal
rigidbody=dynamic
mass=10.5
friction=0.8
restitution=0.3
position=0,1,0
rotation=0,0,0
velocity=0,0,0
angular_velocity=0,0,0
gravity_scale=1
collision_layer=default


.jsimage örneği:

JSEFILE
VERSION 1
TYPE IMAGE
FORMAT PNG
WIDTH=1024
HEIGHT=1024
CHANNELS=RGBA
METADATA=texture_diffuse
[Binary PNG data follows here]

4. Uzun Config Örnekleri
JSEFILE
VERSION 1
TYPE CONFIG
engine_name=JSEngine
engine_version=1.0.0
author=Deniz Studios
enable_physics=true
physics_backend=PhysX
asset_cache=./Assets
scene_cache=./Scenes
max_texture_size=8192
default_shader=standard
log_level=debug
allow_unsigned_packages=false
package_repo=https://packages.engine.js.org
default_scene=main_scene
ui_theme=dark
max_framerate=144
enable_vsync=true
shader_cache=true
texture_compression=ASTC
sound_quality=high
network_enabled=true
max_players=32
ai_enabled=true
terrain_enabled=true
particle_system_enabled=true
default_language=en
supported_resolutions=1920x1080,2560x1440,3840x2160
enable_shadows=true
shadow_quality=ultra
enable_post_processing=true
post_process_profile=cinematic
antialiasing=MSAAx8
vsync=true
debug_overlay=true
performance_stats=true
log_file=./Logs/engine.log

📦 Paket Sistemi (JSP – JSEngine Package System)

JSEngine, modüler paket sistemi (JSP) kullanır.
Paketler resmî kaynaklardan indirilmelidir:

https://packages.engine.js.org

Topluluk paketleri yalnızca resmî onaylı repo üzerinden yüklenir

Zararlı veya marka ihlali yapan paketler engine tarafından engellenir

🔹 Paket Türleri
Paket Türü	Uzantı	Açıklama
Engine Core	.jspe	Motor çekirdeği paketleri
Asset Pack	.jspa	Modeller, shaderlar, sesler
Scene Pack	.jsps	Hazır sahneler ve prefablar
UI Pack	.jspu	Menüler, HUD, dialog sistemleri
Script Pack	.jspr	Lua/JS script modülleri
Tool Pack	.jspt	Editor ve pipeline araçları
🔹 Paket Dosya Yapısı

Örnek bir .jspa paket içeriği:

JSEFILE
VERSION 1
TYPE ASSET_PACKAGE
NAME=FantasyAssets
VERSION=1.2.0
AUTHOR=Deniz Studios
CONTENT=150 ASSETS
DEPENDENCIES=CoreEngine>=1.0.0, PhysicsModule>=1.0.0
SIGNATURE=AB12CD34EF56
ASSET_LIST_START
hero_model.jsasset
enemy_model.jsasset
forest_scene.jses
magic_spell.jspr
UI_HUD.jspr
ASSET_LIST_END


CONTENT → paket içindeki toplam asset sayısı

DEPENDENCIES → gerekli paket veya modül sürümleri

SIGNATURE → paket imzası, güvenliği garanti eder

ASSET_LIST_START/END → paketteki tüm assetleri listeler

🔹 CLI Paket Yükleme Örnekleri

1. Paket yükleme:

jse-cli install packages.engine.js.org/FantasyAssets.jspa


2. Paket kaldırma:

jse-cli uninstall FantasyAssets


3. Paket güncelleme:

jse-cli update FantasyAssets


4. Paket listesi görüntüleme:

jse-cli list
# Output:
# CoreEngine v1.0.0
# PhysicsModule v1.1.0
# FantasyAssets v1.2.0

🔹 GUI Paket Yönetimi

JSEngine GUI’de paket yönetimi şu şekilde yapılır:

Packages Tab açılır

Paket listesi otomatik çekilir: packages.engine.js.org

Paket üzerine tıklanır → yükle, güncelle, kaldır seçenekleri

Paket detayları → version, author, dependency, asset listesi gösterilir

Güvenli olmayan veya imzasız paketler kırmızı ile işaretlenir

🔹 Paket İmzalama

Paketler SHA256 ile imzalanır:

signtool sign /fd SHA256 /a FantasyAssets.jspa


Resmî paketlerde SIGNATURE header’ı bulunur

Engine, paketi yüklemeden önce imzayı doğrular:

Doğruysa yükleme devam eder

Yanlış veya eksikse paket yüklenmez, log’a hata düşer

Örnek Log:

[INFO] Loading package FantasyAssets.jspa
[INFO] Validating signature...
[ERROR] Package signature invalid! Load aborted.
[INFO] Package removed from pending list.

🔹 Bağımlılık Yönetimi (Dependency)

Paketler DEPENDENCIES listesi ile birlikte gelir

CLI veya GUI, eksik bağımlılık varsa uyarı verir

Örnek:

FantasyAssets.jspa requires CoreEngine>=1.0.0, PhysicsModule>=1.0.0
[WARNING] PhysicsModule v0.9.5 detected! Please update to v1.0.0+


Eksik veya hatalı bağımlılıklar yükleme sırasında paketi engeller

🔹 Paket Versiyonlama

Semantic versioning (MAJOR.MINOR.PATCH) kullanılır

Örnek: FantasyAssets v1.2.0

1 → major (geri uyumsuz değişiklikler)

2 → minor (yeni özellik eklemeleri)

0 → patch (hata düzeltmeleri)

Engine, versiyon uyumsuzluğu durumunda yükleme yapmaz:

[ERROR] CoreEngine v0.9.0 < required v1.0.0
[INFO] Package FantasyAssets.jspa not installed.

🔹 Paket İçeriği Örnekleri

Hero Model (hero_model.jsasset):

JSEFILE
VERSION 1
TYPE ASSET
NAME=Hero
FORMAT=FBX
SIZE=24576
CHECKSUM=AB12CD34EF56
TEXTURE=hero_diffuse.jsimage
MATERIAL=standard.mtl
COLLIDER=capsule


Magic Spell Script (magic_spell.jspr):

// Magic spell behavior
function castSpell(target){
    if(target.isEnemy){
        target.health -= 50;
        spawnParticle("fire", target.position);
    }
}


Forest Scene (forest_scene.jses):

JSEFILE
VERSION 1
TYPE SCENE
NAME=EnchantedForest
ASSETS=hero_model, enemy_model, trees, rocks
LIGHTING=day
PHYSICS_ENABLED=true

🧲 Physics Engine (PhysX) Entegrasyonu

JSEngine, fizik simülasyonu için NVIDIA PhysX kullanır.

Rigid body, collider, material ve sahne desteği

Gerçek zamanlı çarpışma ve kuvvet hesaplamaları

2D ve 3D projelerde yüksek performanslı simülasyon

Native köprü katmanı ile C++ ve Python’dan erişim

🔹 Temel Physics Kuralları

Rigid Body: Fizik motorunda hareket eden nesneler

Collider: Nesnenin çarpışma sınırları

Material: Sürtünme ve esneklik özellikleri

Gravity: Küresel yer çekimi

Collision Layer: Çarpışma grupları

🔹 Collider Örnekleri

Küpten oluşan collider:

JSEFILE
VERSION 1
TYPE PHYSX
NAME=BoxCollider
SHAPE=box
DIMENSIONS=2,2,2
MATERIAL=metal
RIGIDBODY=dynamic
POSITION=0,0,0
ROTATION=0,0,0


Küresel collider:

JSEFILE
VERSION 1
TYPE PHYSX
NAME=SphereCollider
SHAPE=sphere
RADIUS=1.5
MATERIAL=bouncy
RIGIDBODY=static
POSITION=5,0,0


Capsule collider (karakter):

JSEFILE
VERSION 1
TYPE PHYSX
NAME=CharacterCollider
SHAPE=capsule
HEIGHT=2
RADIUS=0.5
MATERIAL=flesh
RIGIDBODY=dynamic
POSITION=0,1,0

🔹 RigidBody Ayarları
RIGIDBODY=dynamic
MASS=10.5
LINEAR_DAMPING=0.1
ANGULAR_DAMPING=0.05
FRICTION=0.8
RESTITUTION=0.3
GRAVITY_SCALE=1.0


dynamic → hareket eden cisim

static → sabit cisim

kinematic → hareket eden ama kuvvet uygulamayan cisim

🔹 Physics Scene Örnekleri

Orman sahnesi Physics setup:

JSEFILE
VERSION 1
TYPE PHYSX
NAME=EnchantedForestScene
GRAVITY=0,-9.81,0
COLLISION_LAYER_DEFAULT=true
COLLISION_LAYER_ENEMY=true
COLLISION_LAYER_PLAYER=true


RigidBody ve collider ekleme:

ADD_RIGIDBODY hero_model.jsasset
ADD_COLLIDER CharacterCollider
ADD_RIGIDBODY tree_model.jsasset
ADD_COLLIDER BoxCollider

🔹 Simülasyon Snippetleri (JS)
// Physics step update
function updatePhysics(deltaTime){
    PhysicsScene.step(deltaTime);
    
    // Rigid bodies update
    for(let obj of PhysicsScene.objects){
        obj.updatePosition();
        obj.updateRotation();
    }
}

// Collision event
PhysicsScene.onCollision((objA, objB)=>{
    console.log(`Collision detected: ${objA.name} ↔ ${objB.name}`);
    if(objA.isPlayer && objB.isEnemy){
        objB.health -= 10;
    }
});

🔹 Python Bridge Örnekleri
import jse_physx as physx

scene = physx.Scene(gravity=(0, -9.81, 0))
hero = physx.RigidBody(name="Hero", shape="capsule", mass=10.5)
tree = physx.RigidBody(name="Tree", shape="box", mass=0, static=True)

scene.add(hero)
scene.add(tree)

for _ in range(60):
    scene.step(1/60)
    print(hero.position)


Python ile engine’e doğrudan erişim

Physics simülasyonunu script üzerinden kontrol edebilme

EXE veya editor içinde aynı simülasyon altyapısı kullanılır

🔹 Collision Layer ve Mask Örnekleri
JSEFILE
VERSION 1
TYPE PHYSX
COLLISION_LAYERS=PLAYER,ENEMY,ENVIRONMENT
MASK_PLAYER=ENEMY|ENVIRONMENT
MASK_ENEMY=PLAYER|ENVIRONMENT
MASK_ENVIRONMENT=ALL


MASK → hangi layer ile çarpışacağı

Oyuncu düşmanla, düşman oyuncu ve çevreyle çarpışır

🔹 Physics Debug Log Örnekleri
[INFO] PhysicsScene step: deltaTime=0.016
[INFO] RigidBody Hero: position=0,1,0
[INFO] Collision detected: Hero ↔ Enemy
[WARNING] Object Enemy mass exceeds recommended limit (50kg)
[INFO] PhysicsScene completed step.


Debug ve performans analizi için log sistemi

Hata veya uyarılar gerçek zamanlı gösterilir

🔐 Güvenlik ve Dosya İmzalama

JSEngine, asset ve paket güvenliğini sağlamak için imza ve header kontrolleri kullanır.

Tüm .jsasset, .jsconf, .physx ve paket dosyaları zorunlu imza taşır

Eksik veya yanlış imzalı dosyalar yüklenmez

EXE ve PyInstaller paketleri de imzalanabilir

🔹 Dosya İmza Kontrolü

Örnek imzalı paket:

JSEFILE
VERSION 1
TYPE ASSET_PACKAGE
NAME=FantasyAssets
SIGNATURE=AB12CD34EF56


Engine, paketi yüklemeden önce şu kontrolü yapar:

function validatePackage(packageFile){
    if(!packageFile.SIGNATURE){
        console.error("Package missing signature! Load aborted.");
        return false;
    }
    if(!verifySignature(packageFile)){
        console.error("Package signature invalid! Load aborted.");
        return false;
    }
    return true;
}

🔹 EXE ve PyInstaller Metadata

EXE’ye versiyon, açıklama ve imza eklenebilir

Örnek PyInstaller spec snippet:

# pyinstaller --onefile main.py
a = Analysis(['main.py'],
             pathex=['./src'],
             binaries=[],
             datas=[('Assets/*','Assets')],
             hiddenimports=[],
             hookspath=[],
             runtime_hooks=[],
             cipher=block_cipher)

exe = EXE(a.scripts,
          a.binaries,
          a.zipfiles,
          a.datas,
          name='JSEngine',
          debug=False,
          strip=False,
          upx=True,
          console=True,
          version='1.0.0',
          icon='icon.ico')


version, icon, description metadata ile EXE’ye gömülür

EXE imzalama örneği (Windows signtool):

signtool sign /fd SHA256 /a JSEngine.exe

🔹 Self-Signed Certificate Örnekleri

PowerShell ile sertifika oluşturma:

$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=DenizStudios" -KeyExportPolicy Exportable -KeySpec Signature -NotAfter (Get-Date).AddYears(5) -CertStoreLocation Cert:\CurrentUser\My


Bu sertifika ile EXE ve paketler imzalanabilir

Sertifika PFX olarak dışa aktarılabilir:

Export-PfxCertificate -Cert $cert -FilePath .\DenizStudios.pfx -Password (ConvertTo-SecureString -String "StrongPass123!" -Force -AsPlainText)

🔹 Header ve Imza Kontrol Örnekleri
function validateFileHeader(file){
    if(file[0] !== "JSEFILE" || file[1] !== "VERSION 1"){
        console.error("Invalid JSE file header!");
        return false;
    }
    if(!file.SIGNATURE){
        console.warn("Unsigned file detected!");
        return false;
    }
    return true;
}


Header eksikse dosya parse edilmez

Log’a “Invalid JSE file” düşer

Asset listesine dahil edilmez

🔹 EXE/Asset Log Örnekleri
[INFO] Loading asset hero_model.jsasset
[INFO] Validating header...
[INFO] Signature verified: AB12CD34EF56
[INFO] Asset loaded successfully.
[WARNING] Asset enemy_model.jsasset missing signature! Load aborted.
[ERROR] PhysicsScene step failed: object mass exceeds limit
[INFO] Package FantasyAssets.jspa loaded.


INFO → başarılı işlemler

WARNING → uyarılar, eksik veya unsigned dosyalar

ERROR → kritik hatalar, engine yüklemesini durdurur

🔹 EXE Metadata ve İmza Kontrol

EXE çalıştırıldığında engine, embedded metadata’yı okur:

let exeMeta = getExeMetadata("JSEngine.exe");
if(exeMeta.version !== "1.0.0"){
    console.warn("Running EXE version mismatch!");
}
if(!verifyExeSignature("JSEngine.exe")){
    console.error("EXE signature invalid!");
    process.exit(1);
}


Metadata ve imza doğrulaması resmî sürümlerde zorunlu

🔹 Hata ve Uyarı Senaryoları

Unsigned paket yüklemeye çalışmak:

jse-cli install FantasyAssets_unsigned.jspa
[ERROR] Package signature missing! Load aborted.
[INFO] Package removed from pending list.


Eksik dependency uyarısı:

jse-cli install FantasyAssets.jspa
[WARNING] Required PhysicsModule v1.0.0 not found!
[ERROR] Package cannot be loaded due to missing dependency.


Invalid file header:

Loading file enemy_model.jsasset
[ERROR] Invalid JSE file header! Skipping.

🔹 Asset Cache ve Security

Tüm assetler Assets/ dizininde cache’lenir

Header ve imza doğrulama yapılmadan engine cache’e yazılmaz

Cache temizleme komutu:

jse-cli clear-cache
[INFO] Asset cache cleared successfully.
🖥️ UI ve 2D Modüller

JSEngine, 2D UI ve HUD sistemleri için JSEUI modülünü kullanır:

UI Game: Menü, HUD, dialog

Dynamic Layout: Çözünürlüğe duyarlı tasarım

Event Binding: Buton, slider ve input kontrolleri

🔹 UI Örnekleri

Main Menu UI

JSEFILE
VERSION 1
TYPE UI
NAME=MainMenu
ELEMENTS=StartButton,OptionsButton,ExitButton
LAYOUT=Vertical
THEME=Dark


Start Button Event Snippet (JS)

StartButton.onClick(()=>{
    loadScene("main_scene.jses");
    console.log("Main Scene loaded!");
});


HUD Example

JSEFILE
VERSION 1
TYPE UI
NAME=PlayerHUD
ELEMENTS=HealthBar,StaminaBar,ManaBar,ScoreLabel
POSITION=TopRight
THEME=Fantasy

🌐 Network Örnekleri

JSEngine network modülü, multiplayer ve server-client senaryoları için kullanılır:

// Server setup
const server = new JSEngine.Network.Server(7777, maxPlayers=32);

server.onConnect((client)=>{
    console.log(`Player connected: ${client.id}`);
    client.send("Welcome to JSEngine World!");
});

server.onMessage((client, msg)=>{
    console.log(`Received from ${client.id}: ${msg}`);
    broadcast(msg);
});


Client bağlantısı:

const client = new JSEngine.Network.Client("127.0.0.1", 7777);
client.onMessage((msg)=>console.log(msg));
client.send("Hello server!");

🧩 Gelişmiş Asset Kullanım Örnekleri

Dynamic Asset Loading

let hero = AssetLoader.load("hero_model.jsasset");
let forest = AssetLoader.load("forest_scene.jses");

scene.add(hero);
scene.add(forest);


Shader ve Texture Binding

let shader = ShaderLoader.load("standard.glsl");
let texture = TextureLoader.load("hero_diffuse.jsimage");

hero.material.shader = shader;
hero.material.texture = texture;


Physics ve Asset Entegrasyonu

PhysicsScene.addRigidBody(hero, "CharacterCollider");
PhysicsScene.addCollider(forest, "BoxCollider");

🔹 Physics Script Snippetleri

Gravity Toggle

function toggleGravity(enabled){
    PhysicsScene.gravity = enabled ? Vector3(0,-9.81,0) : Vector3(0,0,0);
}


Collision Event Handling

PhysicsScene.onCollision((a, b)=>{
    if(a.name=="Hero" && b.type=="Enemy"){
        a.health -= 20;
        console.log("Hero hit by enemy!");
    }
});


Force Application

function applyImpulse(obj, forceVector){
    obj.rigidBody.applyImpulse(forceVector);
}

🔹 Scene ve Asset Örnekleri

Battle Scene

JSEFILE
VERSION 1
TYPE SCENE
NAME=BattleArena
ASSETS=Hero,Enemy1,Enemy2,Environment,ParticleEffects
LIGHTING=Dynamic
WEATHER=None
PHYSICS_ENABLED=true


Particle Example

JSEFILE
VERSION 1
TYPE ASSET
NAME=FireSpell
TYPE=Particle
EMITTER=HeroHand
LIFETIME=2.5
PARTICLE_COUNT=100
COLOR=Orange


Audio Example

JSEFILE
VERSION 1
TYPE ASSET
NAME=BattleTheme
FORMAT=MP3
VOLUME=0.8
LOOP=true

🔹 Modüler 2D Sprite Kullanımı

Sprite Asset

JSEFILE
VERSION 1
TYPE ASSET
NAME=Coin
FORMAT=PNG
SIZE=256x256
FRAMES=6
ANIMATION=Rotate


Animation Script

let coin = AssetLoader.load("Coin.jsasset");
coin.animate("Rotate", loop=true);


Collision with Player

PhysicsScene.onCollision((player, coin)=>{
    if(player.name=="Hero"){
        player.score += 10;
        coin.destroy();
    }
});

🔹 Networked Multiplayer Physics

Syncing RigidBodies

server.onUpdate(()=>{
    for(let obj of PhysicsScene.objects){
        broadcast({
            id: obj.id,
            position: obj.position,
            rotation: obj.rotation
        });
    }
});


Client Side

client.onMessage((data)=>{
    let obj = scene.getObjectById(data.id);
    if(obj){
        obj.position = data.position;
        obj.rotation = data.rotation;
    }
});

🛠️ Advanced Config ve Debugging

JSEngine, gelişmiş yapılandırma ve debug araçları sunar:

🔹 Engine Config Örnekleri
JSEFILE
VERSION 1
TYPE CONFIG
engine_name=JSEngine
engine_version=1.0.0
enable_physics=true
enable_network=true
enable_multithreading=true
max_threads=8
enable_profiling=true
log_level=debug
enable_asset_cache=true
cache_dir=./Assets
default_scene=main_scene.jses
default_ui=MainMenu.jsui
ui_theme=dark
enable_vsync=true
max_framerate=144
antialiasing=MSAAx8
shadow_quality=ultra
post_processing=enabled
particle_system_quality=high
audio_quality=high
input_mapping=default
enable_debug_overlay=true
performance_stats_file=./Logs/performance.log

🔹 Debugging Örnekleri

Debug Overlay

DebugOverlay.showFPS(true);
DebugOverlay.showPhysics(true);
DebugOverlay.showNetworkTraffic(true);


Console Log Snippet

console.debug("Hero position:", hero.position);
console.info("Enemy spawned at:", enemy.position);
console.warn("Low health warning:", player.health);
console.error("Failed to load asset:", missingAsset);

📊 Performance Metrics

FPS ve frame timing ölçümü

Physics step süresi

Network latency

Asset loading times

Profiling Snippet

Profiler.start("MainLoop");
// Engine update logic
Profiler.stop("MainLoop");
console.log("MainLoop took", Profiler.getTime("MainLoop"), "ms");


Physics Step Profiling

Profiler.start("PhysicsStep");
PhysicsScene.step(deltaTime);
Profiler.stop("PhysicsStep");
console.log("Physics step:", Profiler.getTime("PhysicsStep"), "ms");

🔹 Logging Örnekleri
[INFO] Loading scene main_scene.jses
[DEBUG] Hero model loaded
[DEBUG] Enemy model loaded
[INFO] PhysicsScene step completed in 1.7ms
[WARNING] Texture size exceeds recommended limit
[ERROR] Failed to load sound BattleTheme.mp3
[INFO] Player connected: ID 12345
[DEBUG] Network packet size: 512 bytes
[INFO] Frame rendered in 16ms


INFO → normal bilgi

DEBUG → detaylı geliştirme logu

WARNING → uyarılar, performans veya asset sorunları

ERROR → kritik hatalar, engine durdurabilir

🔹 Profiler ve Performance Monitoring

Memory Profiler

Profiler.start("MemoryUsage");
let memUsage = System.getMemoryUsage();
Profiler.stop("MemoryUsage");
console.log("Memory Usage:", memUsage);


CPU Usage

Profiler.start("CPUUsage");
// Engine update logic
Profiler.stop("CPUUsage");
console.log("CPU Load:", Profiler.getTime("CPUUsage"), "ms");


Network Profiler

Profiler.start("Network");
NetworkModule.sendData(packet);
Profiler.stop("Network");
console.log("Network send time:", Profiler.getTime("Network"), "ms");

🔹 Advanced Config Snippet Örnekleri

Custom Resolution and Display Options

JSEFILE
VERSION 1
TYPE CONFIG
resolution=2560x1440
fullscreen=true
vsync=true
antialiasing=MSAAx8
shadow_quality=ultra
post_processing=true
hdr_enabled=true
ambient_occlusion=true


Physics Simulation Options

physics_accuracy=high
gravity=0,-9.81,0
collision_layer_default=true
collision_layer_player=true
collision_layer_enemy=true
max_physics_substeps=6


Asset Loader Options

enable_asset_cache=true
cache_dir=./Assets
max_texture_size=8192
texture_compression=ASTC
shader_cache=true

🔹 Example of Combined Logging + Debug + Performance
function engineLoop(deltaTime){
    Profiler.start("EngineLoop");
    DebugOverlay.update();

    console.debug("Updating physics scene");
    Profiler.start("PhysicsStep");
    PhysicsScene.step(deltaTime);
    Profiler.stop("PhysicsStep");

    console.debug("Rendering scene");
    Profiler.start("RenderStep");
    Renderer.renderScene(currentScene);
    Profiler.stop("RenderStep");

    Profiler.stop("EngineLoop");
    console.log("EngineLoop total time:", Profiler.getTime("EngineLoop"), "ms");
}


Bu snippet ile hem profiling hem debugging aynı anda yapılabilir

FPS düşüşü, physics step hatası veya network gecikmesi tek logda takip edilir
