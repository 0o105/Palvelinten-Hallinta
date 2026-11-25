
## a. Räpylä

Päätin asentaa **postgresql** demonin

- `sudo apt install postgresql`

Laitoin demonin päälle ja tarkistin sen statuksen

- `sudo systemctl enable --now postgresql`
- `sudo systemctl status postgresql`

![](Assets/h4%20Pizza%20Fantasia.png)

## b. Automaatti

Ansible hakemisto rakenne

![](Assets/h4%20Pizza%20Fantasia-1.png)

**Main.yml**
```yml
- apt:
    name: postgresql
    state:present
```

- `ansible-playbook site.yml` tulos
![](Assets/h4%20Pizza%20Fantasia-2.png)

## c. Asetus

Halusin muuttaa porttia mitä postgresql kuuntelee
- portti **1234**

Hakemisto rakenne:

![](Assets/h4%20Pizza%20Fantasia-4.png)

Tiedostot:

**tasks/main.yml**

``` yml
# Asennetaan postgresql
- apt:
    name: postgresql
    state: present

# käynnistetään postgresql ja laitetaan että se on päällä aina järjestelmän käynnistyessä
- systemd:
    name: postgresql
    state: started
    enabled: true
    
# määritellään template tiedosto ja minne laitetaan conf tiedosto
- template:
    src: postgresql.conf.j2
    dest: /etc/postgresql/17/main/postgresql.conf
    owner: postgres
    group: postgres
    mode: "0644"
  notify: Restart PostgreSQL
```

**handlers/main.yml**

``` yml
# käynnistetään postgresql uudelleen
- name: Restart PostgreSQL
  systemd:
    name: postgresql
    state: restarted
```

**site.yml**

``` yml
- hosts: all
  become: true
  roles:
    - postgres
# määritellään template muuttuja "pg_port"
  vars:
    pg_port: 1234
```

Kopioin alkuperäisen postgresql.conf tiedoston kansioon **roles/postgres/templates/postgresql.conf.j2** ja muutin portin 
**port = 5433** --> **port = {{ pg_port }}** jotta voin muuttaa sitä **site.yml** tiedosont **vars:** kohdassa

![](Assets/h4%20Pizza%20Fantasia-3.png)

kun suoritin `ansible-playbook` 

![](Assets/h4%20Pizza%20Fantasia-5.png)

postgres oli enabled

![](Assets/h4%20Pizza%20Fantasia-6.png)

ja se kuunteli oikeaa porttia

![](Assets/h4%20Pizza%20Fantasia-7.png)

## d. Paikka remonttiin

Disabloin postgresql
- `sudo systemctl disable postgresql`
Poistin postgresql
- `sudo apt purge postgresql`
Poistin `/etc/postgresql/17/main/postgresql.conf`
- `sudo rm /etc/postgresql/17/main/postgresql.conf`

Suoritin ansiblen uudestaan

![](Assets/h4%20Pizza%20Fantasia-8.png)
![](Assets/h4%20Pizza%20Fantasia-9.png)
![](Assets/h4%20Pizza%20Fantasia-10.png)

ansible korjasi tilanteen

## e. Idempotentti

Jotta tila olisi idempotentti ansiblen suorittaminen uudestaan ei pitäisi muuttaa mitään, sillä kaikki pitäisi olla kunnossa

![](Assets/h4%20Pizza%20Fantasia-11.png)

Mikään ei muuttunut joten tila on idempotentti


## f. PARI HANKITTU