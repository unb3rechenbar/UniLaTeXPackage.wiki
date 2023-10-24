Wir werden hier die folegen Programmen anwenden:
MikTex, Straybery Perl

# Installation der Softs
## MikTex
Fangen wir mal an mit MikTex an, das ist ein Pakage Manager und Kompiler für Latex.  
https://miktex.org/download Wir brauchen hier die Windows Version.

Nach die Installation brauchen wir den Adminsitrator modus (, ween es gefragt ist) und gehen zur Seite **Updates**. Dort nehmen wir als Pakage Quelle **Retreive From** einer der vorgeschlagene Webseite. Das Ziel Order **Install in** ist das Ordner wo MikTex installiert ist.  
Es kann sein, dass Pop-ups für fehlende Pakete angezeigt sind, das Wahl von Quelle/Zielordner ist analog.

## Strawberry Perl
Dann brauchen wir Strawbery Perl, der eine Umgebung ist.. https://strawberryperl.com/ Zu installieren ist die 64bit version des Programms.  
Weiter nehmen wir an, dass den programm in C:\Strawberry installiert wurde. Wenn das Programm installiert ist, sollten die folgende environement variables im Path regisitriert werden, sodass latex leicht zugriff zu den Environment hat:
* C:\Strawberry\perl\site\bin
* C:\Strawberry\c\bin
* C:\Strawberry\perl\bin

## VSCode benutzen
Nun muss man nur den Extention **Latex Workshop** in VSCode installieren und eine main.tex erzeugen. Um das PDF zu kompilieren muss man die kleine grünne Pfeile drüken (wenn man sie finden) anstoten im terminal, in der Ordner des main.tex sein und die folgende Befehl geben: `pdflatex main.tex` .

# Eigenes Pakage anwenden
Die Flexibilität von MikTex erlaubt seine eigene Packete anzuwenden. Dafür muss man die TexMF Struktur anwenden: 

    | mytextmf
       | tex
           |latex
               |Pakete 1
                  PackageName1.sty
                   ...
               |Pakete 2
                ...

Wenn das Ordner für die persönlische Pakete erzeugt ist, muss man einfach in MikTex unter die Kategorie **Settings** und dann **Directories** eine neue Variable addieren. Wähle dafür den komplete Pfad von _mytextmf_. Z.B. `C:\User\Document\LatexStuff\mytextmf`. Ich empfehle dann den Rechner neuzustarten, sodass das System unseren Variable wieder schön populiert.   
Schleißlich kann man in seinem main.tex einfach \includepackage{PackageName1} anrufen.
