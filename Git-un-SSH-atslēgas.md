# Git 

[Git](https://git-scm.com/) ir versiju kontroles sistēma, kas palīdz organizēt un sekot izmaiņām programmēšanas projektos. Tā ļauj izveidot vairākas versijas vienā projektā, tādējādi atvieglojot sadarbību un koordinēšanu starp vairākiem izstrādātājiem.

Git Programmēšana 2 kursā, pa lielam, nav iekļauts pamatprogrammā, taču lai turpinātu iesākto gaitu, redzēt, ko nozīmē būt programmētājam, apgūt Git kā tādu veicina labu programmētāja praksi, sadarbību un organizāciju, kā arī atvieglo izmaiņu pārvaldīšanu projektos, mājasdarbu pildīšanu, nodošanu, novērtēšanu un analīzi.

[YT: Git on Windows](https://www.youtube.com/watch?v=tRZGeaHPoaw)

### Sidenote

Kad redzat instrukcijās `<name>`, vai `<surname>` vai `<your.email@citadaskola.lv>`, tad tā vietā teksts jāaizvieto ar savu vārdu, uzvārdu vai e-pastu, piemēram - manā personīgajā gadījumā - `roberts`, `roberts.rozkalns@citadaskola.lv`.

## Instalācija uz Windows
1. [GitSCM Getting Started Guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git#_installing_on_windows)

* `Adjusting your path environment` -> izvēlies option `Use Git Bash only`
* `Line endings` -> Checkout as-is, commit Unix-style line endings (nozīmē to, ka nemainīs failus, kad tie atnāk, bet konvertēs tos uz Unix-style commit'os.

## GitBash default terminal for PHPStorm
1. https://medium.com/code-complete/using-git-bash-with-phpstorm-10f8d54a96da

## Git pamatuzstādījumi

Šie uzstādījumi ļaus identificēties pie commit'iem, lai zinātu, kurš ir veicis izmaiņas, kurš ir jāraksta projekta vēsturē kā koda labotājs. Atkal, strādājot vienatnē, varbūt tam nav pārāk liela nozīme, taču nekad nevar zināt, kad Jūsu projekts izaugs lielāks, un pareizi ieraksti vēsturē ir noderīgi.

```shell
git config --global user.name "<name> <surname>"
git config --global user.email "<name.surname@citadaskola.lv>"
```

## SSH atslēgu ģenerēšana
#
1. Pārliecinies, ka ir izveidota `.ssh` mapīte "home" direktorijā.
```
mkdir -p ~/.ssh
```

2. Izveido jaunu SSH atlēgu izpildot komandu, `<name>` vietā ieraksti savu vārdu, piemēram `adrians_a`
```
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/<name>
```

ed25519 ir viens no cryptograhpic algoritmiem, kuri lietoti, lai ģenerētu SSH atslēgu pārus

