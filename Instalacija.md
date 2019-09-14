# Dan 2

1. Napravi nalog na Github-u

1. Instaliraj Python programski jezik putem Anakonda paketa: [https://www.anaconda.com/distribution/#windows](https://www.anaconda.com/distribution/#windows) (64 bit instalacija za Windows ili sistem koji imate na racunaru)

1. Instaliraj git: [https://git-scm.com/downloads](https://git-scm.com/downloads) (bice korak za instalaciju tekst editora - izaberi Atom)

1. Instaliraj text editor, ako vec nisi putem git instalacije

1. Korak koji cemo danas preskociti, a ko se upusti u vode programiranja u python-u ce ga kad tad trebati:

* Preporuceno je koristiti virtual environment, da ga instaliras:

`conda create -n moj_python python=3.7`

* Aktiviraj `moj_python`:

`activate moj_python`

## Kloniraj repozitorij

Da kreiraš lokalnu kopiju ovog repozitorija:

* Kreiraj rašlju repozitorija (Fork, u browser-u) [https://github.com/milicag/unibl_radionica](https://github.com/milicag/unibl_radionica)

* Kloniraj svoju rašlju repozitorija.

## Pristupi materijalima

Materijali sa repozitorija su sad kopirani lokalno u folder sa imenom repozitorija

Pokreni [jupyter](https://jupyter.org/about) lab sa tog foldera:

`jupyter lab`

Ko zeli moze koristiti i jupyter notebook:

`jupyter notebook`

# Dan 3

1. Kloniraj [https://github.com/LBNL-ETA/MSWH](https://github.com/LBNL-ETA/MSWH) repozitorij prema uputstvima na `readme` fajlu tog repozitorija.

1. Instaliraj MSWH prema uputstvima i istrazi primjere u jupyter notebook fajlovima uz pomoc jupyter lab-a, kao i [Django](https://www.djangoproject.com) aplikaciju.

## Modelica alati

[Skini Open Modelica softver](https://openmodelica.org/download/download-windows)

Za one koji su spremni da privremeno napuste Windows, sto vjerovatno necemo stici u ovoj iteraciji:

Instaliraj Ubuntu virtuelnu masinu koristeci, na primjer, Virtual Box

* Virtual Box (besplatna verzija): [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

* Ubuntu (besplatni download): [https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)

* [Docker Engine](https://docs.docker.com/install/linux/docker-ce/ubuntu/), [Docker first steps](https://docs.docker.com/v17.09/get-started/)

* [Docker with JModelica](https://github.com/lbl-srg/docker-ubuntu-jmodelica)

* [Dymola Trial](https://www.3ds.com/products-services/catia/products/dymola/trial-version/)
