# Parolu! por Linukso

Parolu! laŭtlegas esperantajn dokumentojn per la neŭrala voĉo Vera. Post instalado ĝi povas legi dokumentojn kaj krei sonlibrojn sen interreta konekto. Vi povas konservi dokumentojn en loka biblioteko, rekomenci ĉe la lasta legopozicio kaj eksporti elektitajn ĉapitrojn kiel WAV aŭ MP3.

Parolu! malfermas EPUB, PDF, Word (DOC kaj DOCX), ODT, RTF, HTML, Markdown, FB2 kaj simplajn tekstodosierojn. Ĝi ankaŭ povas rekoni tekston en skanitaj esperantaj PDF-oj.

## Elŝuti kaj instali

- [Elŝuti parolu.flatpak por Linukso x86_64](https://github.com/awender/Parolu-Linux-Releases/releases/latest/download/parolu.flatpak)
- [Elŝuti la respondan fontkodon](https://github.com/awender/Parolu-Linux-Releases/releases/latest/download/parolu-source.tar.gz)
- [Elŝuti la SHA-256-kontrolsumon](https://github.com/awender/Parolu-Linux-Releases/releases/latest/download/SHA256SUMS)
- [Plej nova eldono](https://github.com/awender/Parolu-Linux-Releases/releases/latest) · [Ĉiuj eldonoj](https://github.com/awender/Parolu-Linux-Releases/releases)

1. Se Flatpak ankoraŭ mankas, instalu ĝin laŭ la [instrukcioj por via Linuksa distribuo](https://flatpak.org/setup/).
2. Elŝutu `parolu.flatpak`. Malfermu terminalon en la dosierujo, kie vi konservis ĝin.
3. Aldonu la deponejon por la rultempa medio kaj instalu la pakaĵon per la jenaj komandoj.

   ```sh
   flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
   flatpak install --user flathub org.freedesktop.Platform//25.08
   flatpak install --user ./parolu.flatpak
   ```

4. Malfermu **Parolu!** el la aplikaĵmenuo aŭ rulu `flatpak run hu.ilei.Parolu`.

Se vi elŝutis ankaŭ `SHA256SUMS`, konservu ĝin apud la elŝutitaj dosieroj kaj rulu `sha256sum --ignore-missing -c SHA256SUMS` antaŭ instalado. Por ĝisdatigi Parolu!, elŝutu la novan pakaĵon kaj rulu `flatpak install --user --reinstall ./parolu.flatpak`.

## Laŭvole uzi Vera kun Speech Dispatcher

Vera jam funkcias en Parolu! por legado kaj kreado de sonlibroj. Se vi volas uzi ĝin ankaŭ en Orca aŭ alia aplikaĵo kongrua kun Speech Dispatcher, malfermu **Agordoj → Vera en Speech Dispatcher**. Elektu **Instali Vera**, konservu la proponitan instalilon kaj elektu **Kopii komandon**. Algluu la komandon en terminalon, premu Enter kaj sekvu la instrukciojn. En Orca elektu la modulon `parolu-vera` kaj la voĉon **Vera** (`eo`).

## Permesiloj

Vera estas voĉmodelo evoluigita kaj trejnita de la projekto Parolu! kaj distribuata ene de la aplikaĵa pakaĵo.

La programkodo de Parolu! estas licencita laŭ [GNU GPL, versio 3 aŭ posta](https://www.gnu.org/licenses/gpl-3.0.html). Ĉiu eldono enhavas sian respondan fontkodon, konstruinstrukciojn kaj aplikeblajn permesilojn en `parolu-source.tar.gz`.

[Oficiala retejo de Parolu!](https://parolu.ilei.hu)
