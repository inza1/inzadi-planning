# Général-Osiris panning — inza tools-pan

Plugin de panoramique VST3 (Windows / macOS) : **Level, Delay, Spectral, Phase**, 33 presets, taille 50–100 %.

## Installation en 3 étapes (sans rien installer sur ton ordi)

**1. Mets le projet sur GitHub (gratuit, dans le navigateur)**
- Crée un compte sur github.com → **New repository** → nom : `osiris-panning` → **Create repository**.
- Clique **uploading an existing file**, glisse tout le contenu du dossier dézippé, puis **Commit changes**.
- Vérifie que `.github/workflows/build.yml` est bien là. Sinon : **Add file → Create new file**, nom
  `.github/workflows/build.yml`, colle le contenu du fichier `workflow-build.yml`, puis Commit.

**2. Récupère l'installateur**
- Onglet **Actions** → clique sur la dernière exécution → attends le ✔ vert (5–10 min).
- En bas, **Artifacts** : télécharge `INSTALLATEUR-Windows` ou `INSTALLATEUR-Mac`.

**3. Installe**
- **Windows** : dézippe, double-clique `Installer-General-Osiris-panning-Windows.exe` → Suivant → Installer.
  (Si « Windows a protégé votre ordinateur » : *Informations complémentaires → Exécuter quand même*.)
- **Mac** : double-clique le `.pkg`. (Si bloqué : clic droit → **Ouvrir**.)

Puis ouvre ton logiciel de musique, **rescanne les plugins** et cherche « Général-Osiris panning ».

## Alternative « glisser-déposer »
Si tu as déjà le dossier `.vst3`, mets-le à côté de `installer/Installer_Windows.bat` (double-clic, accepte l'admin)
ou `installer/Installer_Mac.command` (double-clic ; si bloqué : clic droit → Ouvrir), il se copie tout seul au bon endroit.

## Compiler en local (avancé)
```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target OsirisPanning_VST3
```
Test du moteur DSP : `g++ -std=c++17 -O2 test/test_core.cpp -o t && ./t`

## Fonctions
Pan -100…+100 % avec glissement ; Level (lois 0/-3/-4,5/-6 dB + Vol Comp) ; Delay (1x/4x/10x/16x) ;
Spectral et Phase (1x/2x/4x) ; inverseurs L|R par section ; Pre Panning (trims, polarité, Flip, Width) ;
33 presets ; Size 50/70/80/90/100 %.

Si ton logiciel n'aime pas l'accent, remplace « Général » par « General » dans `CMakeLists.txt` et `installer/windows.iss`.
