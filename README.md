# Magic-VLSI (GitHub Codespaces Kurulum ve Kullanım Rehberi)

1. GitHub hesabınıza giriş yapın ve yeni bir depo (**New Repository**) oluşturun (örneğin adını `Magic-VLSI` koyun ve **Add a README file** kutucuğunu işaretleyip oluşturun).
2. Deponun ana sayfasında yeşil renkli **`<> Code`** butonuna tıklayın.
3. **Codespaces** sekmesine geçip **Create codespace on main** butonuna basın. Tarayıcıda bulut tabanlı bir VS Code ekranı ve altında siyah bir **Terminal** açılacaktır.
4. Açılan alt taraftaki terminale aşağıdaki komutları sırasıyla yapıştırıp **Enter**'a basın *(kurulum yaklaşık 1-2 dakika sürer)*:
   ```bash
   sudo apt-get update
   sudo apt-get install -y magic xfce4 novnc websockify tightvncserver
   ```
5. VNC sunucusunu başlatın:
   ```bash
   vncserver :1 -geometry 1280x800 -depth 24
   ```
   * **Password:** 6-8 karakterli bir şifre belirleyip yazın ve Enter'a basın *(yazarken ekranda harf görünmez, normaldir)*.
   * **Verify:** Aynı şifreyi tekrar yazıp Enter'a basın.
   * **Would you like to enter a view-only password (y/n)?** sorusuna `n` yazıp Enter'a basın.

6. Web üzerinden görüntülemek için `websockify` aracını başlatın:
   ```bash
   websockify -D --web=/usr/share/novnc/ 6080 localhost:5901
   ```
7. Masaüstü arayüzünü arka planda aktif edin:
   ```bash
   DISPLAY=:1 startxfce4 &
   ```
8. VS Code ekranının alt panelindeki **Ports** sekmesine tıklayın *(görünmüyorsa `Terminal` yazısının yanındaki `...` üç noktaya basıp **Ports** seçin)*.
9. Listede **6080** portunun üzerine farenizi getirin ve sağda beliren **dünya ikonuna (Open in Browser)** tıklayın.
10. Yeni açılan sekmede **`vnc.html`** bağlantısına tıklayın.
11. Ekrandaki **Connect** butonuna basın ve belirlediğiniz şifreyi girin. Karşınıza Linux masaüstü gelecektir.
12. Sanal masaüstü sekmesinde sol üst köşedeki **Applications > Terminal Emulator** menüsünden masaüstü terminalini açın ve proje klasörüne gidip Magic'i başlatın:
    ```bash
    cd /workspaces/Magic-VLSI
    magic -d XR -T scmos
    ```
13. Eğer bilgisayarınızdaki hazır bir `.mag` dosyasını açacaksanız, dosyayı GitHub deponuza yükleyin *(veya VS Code sol menüsüne sağ tıklayıp **Upload** seçin; GitHub web arayüzünden yüklediyseniz terminalde `git pull` çalıştırın)*.
14. Sanal masaüstünde açılan Magic komut penceresine (`tkcon`) aşağıdaki komutları yazdığınızda dosyanız açılacaktır:
    ```tcl
    cd /workspaces/Magic-VLSI
    load dosya_adi
    ```
    *(Not: Çizimi ekrana sığdırmak için çizim penceresine tıklayıp klavyeden `v` tuşuna basabilirsiniz.)*

15. Dosyayı kaydetmek ve SPICE netlist (`.spice`) dosyasını oluşturmak için Magic komut penceresine şu komutları yazın:
    ```tcl
    save "yeni_dosya_adi"
    extract all
    ext2spice scale off
    ext2spice
    ```
    Bu işlemlerden sonra `.mag`, `.ext` ve `.spice` dosyalarınız doğrudan `/workspaces/Magic-VLSI` klasöründe oluşacaktır.

16. Eğer daha sonra tekrar giriş yapmak isterseniz codespaceinizi açıp oradaki terminale:
   ```tcl
   vncserver :1 -geometry 1280x800 -depth 24
   websockify -D --web=/usr/share/novnc/ 6080 localhost:5901
   DISPLAY=:1 startxfce4 &
   ```
yazabilirsiniz. Not: VNC şifresini daha önce belirlediğiniz için bu sefer tekrar şifre sormayacaktır. 

