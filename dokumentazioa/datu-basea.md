---
layout: page
title: datu-basea
---

# Datu-baseen Dokumentazioa — Erronka 2 (Streaming Plataforma)

> **Datu-basearen izena:** `erronka2_db`

Dokumentazio honek **SISA - Erronka 2**-ko datu-basearen diseinu fisikoa, osotasun-arauak, kontsultak, urruneko konexioa, transakzioak eta datuen manipulazioa (DML) jasotzen ditu, **MySQL / MariaDB (XAMPP)** erabiliz.

---

## 1.1. Datu-basea

Datu-basea **XAMPP**eko MySQL/MariaDB zerbitzarian sortu da. Lehenik eta behin 1. erronkan egindako diagrama hartu dugu eta hau pasa dugu "shell" bidez. Hemen jarri dugun SQL kodigoarekin egin dugu gure datu-basea, hemen hainbat taula, informazio eta erlazio egin ditugu.

![E-R Diagrama](../dokumentazioa/datu-base-argazkiak/1.png)

![Diseinu erlazionala phpMyAdmin-en](../dokumentazioa/datu-base-argazkiak/2.png)

---

## 1.2. Eredu erlazionaleko taulak (`CREATE` sententziak)

11 taula sortu dira, E-R diagramako entitateak, `1:N` erlazioak, `N:M` erlazioa (`Ikusi`) eta `ISA` jerarkia (`Edukia` -> `Seriea`, `Pelikula`, `Dokumentala`) islatuz:

```sql
CREATE DATABASE erronka2_db
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE erronka2_db;

CREATE TABLE Plana (
    ID_Plan INT AUTO_INCREMENT PRIMARY KEY,
    Mota VARCHAR(50) NOT NULL,
    CONSTRAINT uq_plana_mota UNIQUE (Mota),
    CONSTRAINT chk_plana_mota CHECK (Mota IN ('Oinarrizkoa', 'Estandarra', 'Premium'))
);

CREATE TABLE Erabiltzailea (
    ID_Erabiltzailea INT AUTO_INCREMENT PRIMARY KEY,
    Izena VARCHAR(50) NOT NULL,
    Abizena VARCHAR(80) NOT NULL,
    NAN VARCHAR(15) NOT NULL,
    Mugikor_zenbakia VARCHAR(20),
    E_maila VARCHAR(100) NOT NULL,
    ID_Plan INT NOT NULL,
    CONSTRAINT uq_erabiltzailea_nan UNIQUE (NAN),
    CONSTRAINT uq_erabiltzailea_emaila UNIQUE (E_maila),
    CONSTRAINT chk_erabiltzailea_nan CHECK (NAN REGEXP '^[0-9]{8}[A-Za-z]$'),
    CONSTRAINT fk_erabiltzailea_plana
        FOREIGN KEY (ID_Plan) REFERENCES Plana(ID_Plan)
        ON DELETE RESTRICT ON UPDATE CASCADE
);

CREATE TABLE Harpidetza (
    Id_Harpidetza INT AUTO_INCREMENT PRIMARY KEY,
    Hasiera_data DATE NOT NULL,
    Amaiera_data DATE NOT NULL,
    ID_Plan INT NOT NULL,
    CONSTRAINT chk_harpidetza_datak CHECK (Amaiera_data > Hasiera_data),
    CONSTRAINT fk_harpidetza_plana
        FOREIGN KEY (ID_Plan) REFERENCES Plana(ID_Plan)
        ON DELETE RESTRICT ON UPDATE CASCADE
);

CREATE TABLE Rola (
    ID_Rola INT AUTO_INCREMENT PRIMARY KEY,
    Izena VARCHAR(50) NOT NULL,
    ID_Erabiltzailea INT NOT NULL,
    CONSTRAINT fk_rola_erabiltzailea
        FOREIGN KEY (ID_Erabiltzailea) REFERENCES Erabiltzailea(ID_Erabiltzailea)
        ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Edukia (
    ID_Edukia INT AUTO_INCREMENT PRIMARY KEY,
    Izenburua VARCHAR(150) NOT NULL,
    Mota ENUM('Seriea', 'Pelikula', 'Dokumentala') NOT NULL
);

CREATE TABLE Ikusi (
    ID_Rola INT NOT NULL,
    ID_Edukia INT NOT NULL,
    Bistaratzea DATETIME NOT NULL,
    PRIMARY KEY (ID_Rola, ID_Edukia),
    CONSTRAINT fk_ikusi_rola
        FOREIGN KEY (ID_Rola) REFERENCES Rola(ID_Rola)
        ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_ikusi_edukia
        FOREIGN KEY (ID_Edukia) REFERENCES Edukia(ID_Edukia)
        ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Seriea (
    ID_Edukia INT PRIMARY KEY,
    CONSTRAINT fk_seriea_edukia
        FOREIGN KEY (ID_Edukia) REFERENCES Edukia(ID_Edukia)
        ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Pelikula (
    ID_Edukia INT PRIMARY KEY,
    zuzendaria VARCHAR(100) NOT NULL,
    Iraupena_min INT NOT NULL,
    CONSTRAINT chk_pelikula_iraupena CHECK (Iraupena_min > 0),
    CONSTRAINT fk_pelikula_edukia
        FOREIGN KEY (ID_Edukia) REFERENCES Edukia(ID_Edukia)
        ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Dokumentala (
    ID_Edukia INT PRIMARY KEY,
    Gaia VARCHAR(100) NOT NULL,
    Iraupena_min INT NOT NULL,
    CONSTRAINT chk_dokumentala_iraupena CHECK (Iraupena_min > 0),
    CONSTRAINT fk_dokumentala_edukia
        FOREIGN KEY (ID_Edukia) REFERENCES Edukia(ID_Edukia)
        ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Denboraldiak (
    ID_Denboraldia INT AUTO_INCREMENT PRIMARY KEY,
    Zenbakia INT NOT NULL,
    ID_Seriea INT NOT NULL,
    CONSTRAINT chk_denboraldiak_zenbakia CHECK (Zenbakia > 0),
    CONSTRAINT fk_denboraldiak_seriea
        FOREIGN KEY (ID_Seriea) REFERENCES Seriea(ID_Edukia)
        ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Kapituluak (
    ID_Kapituluak INT AUTO_INCREMENT PRIMARY KEY,
    Izena VARCHAR(150) NOT NULL,
    ID_Denboraldia INT NOT NULL,
    CONSTRAINT fk_kapituluak_denboraldia
        FOREIGN KEY (ID_Denboraldia) REFERENCES Denboraldiak(ID_Denboraldia)
        ON DELETE CASCADE ON UPDATE CASCADE
);
```

---

## 1.3. Taulak eta barruan dagoen informazioa

### 1.3.1. Sortutako taula guztiak

```sql
SHOW TABLES;
```

![Sortutako taula guztiak](../dokumentazioa/datu-base-argazkiak/3.png)

### 1.3.2. Informazio guztia

```sql
SHOW COLUMNS FROM erronka2_db.dokumentala;
SHOW COLUMNS FROM erronka2_db.edukia;
SHOW COLUMNS FROM erronka2_db.erabiltzailea;
SHOW COLUMNS FROM erronka2_db.harpidetza;
SHOW COLUMNS FROM erronka2_db.ikusi;
SHOW COLUMNS FROM erronka2_db.kapituloak;
SHOW COLUMNS FROM erronka2_db.pelikula;
SHOW COLUMNS FROM erronka2_db.plana;
SHOW COLUMNS FROM erronka2_db.serieak;
```

![dokumentala zutabeak](../dokumentazioa/datu-base-argazkiak/4.png)
![edukia zutabeak](../dokumentazioa/datu-base-argazkiak/5.png)
![erabiltzailea zutabeak](../dokumentazioa/datu-base-argazkiak/6.png)
![harpidetza zutabeak](../dokumentazioa/datu-base-argazkiak/7.png)
![ikusi zutabeak](../dokumentazioa/datu-base-argazkiak/8.png)
![kapituloak zutabeak](../dokumentazioa/datu-base-argazkiak/9.png)
![pelikula zutabeak](../dokumentazioa/datu-base-argazkiak/10.png)
![plana zutabeak](../dokumentazioa/datu-base-argazkiak/11.png)
![serieak zutabeak](../dokumentazioa/datu-base-argazkiak/12.png)

---

## 1.4. Sortutako tablak

| TAULA | ERREGISTRO KOPURUA |
| :---: | :---: |
| **PLANA** | 3 |
| **HARPIDETZA** | 50 |
| **ERABILTZAILEA** | 50 |
| **ROLA** | 60 |
| **EDUKIA** | 60 (20 serie, 20 pelikula, 20 dokumental) |
| **SERIEA** | 20 |
| **PELIKULA** | 20 |
| **DOKUMENTALA** | 20 |
| **DENBORALDIAK** | 30 |
| **KAPITULUAK** | 60 |
| **IKUSI** | 2.500 (50 erabiltzaile bakoitzeko) |

![phpMyAdmin taulen laburpena](../dokumentazioa/datu-base-argazkiak/13.png)

### Taulen edukia (kapturak)

1. **Dokumentala**  
   ![Dokumentala taula](../dokumentazioa/datu-base-argazkiak/14.png)
2. **Edukia**  
   ![Edukia taula](../dokumentazioa/datu-base-argazkiak/15.png)
   ![Edukia taula](../dokumentazioa/datu-base-argazkiak/16.png)
3. **Erabiltzailea**  
   ![Erabiltzailea taula](../dokumentazioa/datu-base-argazkiak/17.png)
   ![Erabiltzailea taula](../dokumentazioa/datu-base-argazkiak/18.png)
4. **Harpidetza**  
   ![Harpidetza taula](../dokumentazioa/datu-base-argazkiak/19.png)
5. **Ikusi**  
   ![Ikusi taula](../dokumentazioa/datu-base-argazkiak/20.png)
   ![Ikusi taula](../dokumentazioa/datu-base-argazkiak/21.png)
   ![Ikusi taula](../dokumentazioa/datu-base-argazkiak/22.png)
6. **Kapituloak**  
   ![Kapituloak taula](../dokumentazioa/datu-base-argazkiak/23.png)
7. **Pelikula**  
   ![Pelikula taula](../dokumentazioa/datu-base-argazkiak/24.png)
8. **Plana**  
   ![Plana taula](../dokumentazioa/datu-base-argazkiak/25.png)
9. **Rola**  
   ![Rola taula](../dokumentazioa/datu-base-argazkiak/26.png)
   ![Rola taula](../dokumentazioa/datu-base-argazkiak/27.png)
10. **Serieak**  
    ![Serieak taula](../dokumentazioa/datu-base-argazkiak/28.png)

---

## 1.5. Kontsultak

### 1. Zuen datubaseko seriei buruzko informazioa atera (edukiaren_id, kapituloaren tituloa, kapituloaren xehetasunak, seriearen denboraldia edo tituloa, seriearen izena)

```sql
SELECT e.ID_Edukia AS edukiaren_id,
       e.Izenburua AS kapituloaren_tituloa,
       k.Zenbakia AS kapitulo_zenbakia,
       s.Izena AS seriearen_izena
FROM Edukia e
INNER JOIN Kapituloak k ON e.ID_Edukia = k.ID_Edukia
INNER JOIN Serieak s ON k.ID_Serie = s.ID_Serie;
```

![1. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/29.png)
![1. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/30.png)

### 2. Erabiltzaile bakoitzak egin dituen ikustaldi kopuru totala

```sql
SELECT er.ID_Erabiltzailea,
       er.Izena,
       er.Abizena,
       COUNT(i.ID_Edukia) AS ikustaldi_totalak
FROM Erabiltzailea er
LEFT JOIN Rola r ON er.ID_Erabiltzailea = r.ID_Erabiltzailea
LEFT JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
GROUP BY er.ID_Erabiltzailea, er.Izena, er.Abizena;
```

![2. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/31.png)
![2. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/32.png)
![2. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/33.png)

### 3. Edukien zerrenda, ikustaldien arabera ordenatuta. Gehienetik gutxienera (soilik bost ikusienak)

```sql
SELECT e.ID_Edukia,
       e.Izenburua,
       e.Mota,
       COUNT(i.ID_Rola) AS ikustaldiak
FROM Edukia e
LEFT JOIN Ikusi i ON e.ID_Edukia = i.ID_Edukia
GROUP BY e.ID_Edukia, e.Izenburua, e.Mota
ORDER BY ikustaldiak DESC
LIMIT 5;
```

![3. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/34.png)
![3. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/35.png)

### 4. 0 ikustaldi dituzten eduki guztien zerrenda. Eduki denek ikustaldiak badauzkate, sartu ezazu eduki berri bat

**Eduki berria sartzeko:**

```sql
INSERT INTO Edukia (ID_Edukia, Izenburua, Mota) VALUES (51, 'Zeru Urdina', 'Pelikula');
INSERT INTO Pelikula (ID_Edukia, zuzendaria, Iraupena_min) VALUES (51, 'Jon Garaño', 112);
```

![4. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/36.png)
![4. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/37.png)

### 5. Plan bakoitzeko egon diren ikustaldi kopurua

```sql
SELECT p.ID_Plan,
       p.Mota AS plana,
       COUNT(i.ID_Edukia) AS ikustaldi_kopurua
FROM Plana p
LEFT JOIN Erabiltzailea er ON p.ID_Plan = er.ID_Plan
LEFT JOIN Rola r ON er.ID_Erabiltzailea = r.ID_Erabiltzailea
LEFT JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
GROUP BY p.ID_Plan, p.Mota;
```

![5. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/38.png)
![5. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/39.png)

### 6. Suskripzioa kadukatuta edo inaktibo daukaten erabiltzaileen zerrenda (halakorik ez balego, sartu beste erabiltzaile bat)

```sql
SELECT e.NAN, e.Izena, e.Abizena, p.Mota AS Plana, h.Hasiera_data, h.Amaiera_data
FROM ERABILTZAILEA e
INNER JOIN PLANA p ON e.ID_Plan = p.ID_Plan
INNER JOIN HARPIDETZA h ON p.ID_Plan = h.ID_Plan
WHERE h.Amaiera_data < CURDATE();
```

![6. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/40.png)
![6. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/41.png)
![6. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/42.png)

### 7. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala azken hiru hilabetetan (ez du balio MONTH eta horrelako funtzioak erabiltzea)

```sql
SELECT e.NAN, e.Izena, e.Abizena, SUM(p.Prezioa) AS Gastu_totala
FROM erabiltzailea e
INNER JOIN plana p ON e.ID_Plan = p.ID_Plan
INNER JOIN HARPIDETZA h ON p.ID_Plan = h.ID_Plan
WHERE h.Hasiera_data >= '2026-09-16'
GROUP BY e.NAN;
```

![7. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/43.png)
![7. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/44.png)

### 8. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala, baina 20 € baino gehiago gastatu dutenak soilik

```sql
SELECT u.Izena, u.Abizena, SUM(p.Prezioa) AS gastua
FROM Erabiltzailea u
JOIN Harpidetza h ON u.ID_Plan = h.ID_Plan
JOIN Plana p ON h.ID_Plan = p.ID_Plan
GROUP BY u.ID_Erabiltzailea
HAVING SUM(p.Prezioa) > 20;
```

![8. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/45.png)
![8. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/46.png)
![8. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/47.png)

### 9. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala, baina 20 € baino gehiago gastatu dutenak soilik eta abizena A edo B letraz hasten bada

```sql
SELECT u.Izena, u.Abizena, SUM(p.Prezioa) AS gastua
FROM Erabiltzailea u
JOIN Harpidetza h ON u.ID_Plan = h.ID_Plan
JOIN Plana p ON h.ID_Plan = p.ID_Plan
WHERE u.Abizena LIKE 'A%' OR u.Abizena LIKE 'B%'
GROUP BY u.ID_Erabiltzailea
HAVING SUM(p.Prezioa) > 20;
```

![9. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/48.png)
![9. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/49.png)

### 10. Guztira gure plataforman ikusi diren minutu kopurua

Horretarako honek lagundu zaitzake: https://www.datacamp.com/es/doc/mysql/mysql-timestampdiff

```sql
SELECT SUM(IFNULL(p.Iraupena_min, 0) + IFNULL(d.Iraupena_min, 0)) AS Minutu_totalak
FROM IKUSI i
LEFT JOIN pelikula p ON i.ID_Edukia = p.ID_Edukia
LEFT JOIN dokumentala d ON i.ID_Edukia = d.ID_Edukia;
```

![10. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/50.png)
![10. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/51.png)

### 11. Erabiltzaile bakoitzak denera ikusi dituen minutu kopurua

```sql
SELECT u.NAN, u.Izena, u.Abizena, SUM(IFNULL(p.Iraupena_min, 0) + IFNULL(d.Iraupena_min, 0)) AS Minutu_totalak
FROM Erabiltzailea u
LEFT JOIN Rola r ON u.ID_Erabiltzailea = r.ID_Erabiltzailea
LEFT JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
LEFT JOIN Pelikula p ON i.ID_Edukia = p.ID_Edukia
LEFT JOIN Dokumentala d ON i.ID_Edukia = d.ID_Edukia
WHERE p.ID_Edukia IS NOT NULL
   OR d.ID_Edukia IS NOT NULL
GROUP BY u.NAN, u.Izena, u.Abizena;
```

![11. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/52.png)
![11. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/53.png)
![11. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/54.png)

### 12. Zenbat minutu egon da telebista gehien ikusi dituen erabiltzailea?

```sql
SELECT u.Izena, u.Abizena,
       SUM(IFNULL(pe.Iraupena_min, doc.Iraupena_min)) AS minutuak
FROM Erabiltzailea u
LEFT JOIN Rola r ON u.ID_Erabiltzailea = r.ID_Erabiltzailea
LEFT JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
LEFT JOIN Edukia e ON i.ID_Edukia = e.ID_Edukia
LEFT JOIN Pelikula pe ON e.ID_Edukia = pe.ID_Edukia
LEFT JOIN Dokumentala doc ON e.ID_Edukia = doc.ID_Edukia
GROUP BY u.ID_Erabiltzailea
ORDER BY minutuak DESC
LIMIT 1;
```

![12. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/55.png)
![12. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/56.png)

### 13. Zenbat minutu egon da telebista gutxien ikusi dituen erabiltzailea?

```sql
SELECT u.Izena, u.Abizena, IFNULL(SUM(IFNULL(pe.Iraupena_min, doc.Iraupena_min)), 0) AS minutuak
FROM Erabiltzailea u
LEFT JOIN Rola r ON u.ID_Erabiltzailea = r.ID_Erabiltzailea
LEFT JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
LEFT JOIN Edukia e ON i.ID_Edukia = e.ID_Edukia
LEFT JOIN Pelikula pe ON e.ID_Edukia = pe.ID_Edukia
LEFT JOIN Dokumentala doc ON e.ID_Edukia = doc.ID_Edukia
GROUP BY u.ID_Erabiltzailea
ORDER BY minutuak ASC
LIMIT 1;
```

![13. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/57.png)
![13. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/58.png)

### 14. Zenbat eduki ezberdin ikusi ditu erabiltzaile bakoitzak?

Laguntza:
- https://www.mariadbtutorial.com/mariadb-aggregate-functions/mariadb-count/
- https://mariadb.com/docs/server/reference/sql-functions/aggregate-functions/count-distinct

```sql
SELECT u.Izena, u.Abizena,
       COUNT(DISTINCT i.ID_Edukia) AS edukiak
FROM Erabiltzailea u
LEFT JOIN Rola r ON u.ID_Erabiltzailea = r.ID_Erabiltzailea
LEFT JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
GROUP BY u.ID_Erabiltzailea;
```

![14. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/59.png)
![14. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/60.png)
![14. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/61.png)

### 15. Kalkulatu ezazu zenbat ikustaldi izan diren guztira eduki motaren arabera (zenbat film ikustaldi, episodio ikustaldi...). Ez baduzu zure datubasearekin dato hori ateratzea, azaldu nola egin ahal izango zitekeen

```sql
SELECT e.Mota, COUNT(i.ID_Edukia) AS ikustaldiak
FROM Edukia e
LEFT JOIN Ikusi i ON e.ID_Edukia = i.ID_Edukia
GROUP BY e.Mota;
```

![15. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/62.png)
![15. kontsultaren emaitza](../dokumentazioa/datu-base-argazkiak/63.png)

### 16. Sortu itzazu beste 5 kontsulta, gutxienez 3 taula kontsultako eta klasean landutako tresnak erabiliz (`GROUP BY`, `COUNT`, `ORDER BY`, `LEFT JOIN`, `HAVING`, `WHERE`, `LIKE`, `AND`, `OR`, `AS`, `NOT`...)

#### 16.1 Erabiltzaile eta plan bakoitzeko ikustaldiak

```sql
SELECT u.Izena, u.Abizena, p.Mota, COUNT(i.ID_Edukia) AS ikustaldiak
FROM Erabiltzailea u
JOIN Plana p ON u.ID_Plan = p.ID_Plan
LEFT JOIN Rola r ON u.ID_Erabiltzailea = r.ID_Erabiltzailea
LEFT JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
GROUP BY u.ID_Erabiltzailea;
```

![16.1 kontsultaren emaitza](images/39_kontsulta_16_1.png)

#### 16.2 Serie bakoitzeko bistaratze guztiak

```sql
SELECT s.Izena AS Seriea, COUNT(i.ID_Rola) AS Ikustaldiak
FROM serieak s
LEFT JOIN kapituloak k ON s.ID_Serie = k.ID_Serie
LEFT JOIN ikusi i ON k.ID_Edukia = i.ID_Edukia
GROUP BY s.ID_Serie
ORDER BY Ikustaldiak DESC;
```

![16.2 kontsultaren emaitza](images/40_kontsulta_16_2.png)

#### 16.3 Bost erabiltzailek edo gehiagok ikusi dituzten edukiak

```sql
SELECT e.Izenburua, COUNT(i.ID_Edukia) AS ikustaldiak
FROM Edukia e
LEFT JOIN Ikusi i ON e.ID_Edukia = i.ID_Edukia
LEFT JOIN Rola r ON i.ID_Rola = r.ID_Rola
GROUP BY e.ID_Edukia, e.Izenburua
ORDER BY ikustaldiak DESC;
```

![16.3 kontsultaren emaitza](images/41_kontsulta_16_3.png)

#### 16.4 Ikusitako pelikulak eta haien iraupena

```sql
SELECT e.Izenburua, COUNT(i.ID_Edukia) AS ikustaldiak
FROM Edukia e
JOIN Pelikula p ON e.ID_Edukia = p.ID_Edukia
LEFT JOIN Ikusi i ON e.ID_Edukia = i.ID_Edukia
GROUP BY e.Izenburua;
```

![16.4 kontsultaren emaitza](images/42_kontsulta_16_4.png)

#### 16.5 Hamar pelikula baino gehiago ikusi dituzten erabiltzaileak

```sql
SELECT u.Izena, u.Abizena, e.Izenburua
FROM Erabiltzailea u
JOIN Rola r ON u.ID_Erabiltzailea = r.ID_Erabiltzailea
JOIN Ikusi i ON r.ID_Rola = i.ID_Rola
JOIN Edukia e ON i.ID_Edukia = e.ID_Edukia
WHERE e.Mota = 'Pelikula';
```

![16.5 kontsultaren emaitza](images/43_kontsulta_16_5.png)

---

## 1.6. Informazio guztia

| # | Kategoria | SQL kodea / hitz gakoa | Zertarako erabili den |
| :---: | :--- | :--- | :--- |
| 1 | Datu-basea | `DROP DATABASE IF EXISTS` / `CREATE DATABASE` / `USE` | Datu-basea hutsetik sortzeko eta lan egiteko hautatzeko. |
| 2 | Kodifikazioa | `CHARACTER SET utf8mb4` / `COLLATE utf8mb4_unicode_ci` | Euskarazko karaktereak eta azentuak (`ñ`, etab.) arazorik gabe gordetzeko. |
| 3 | Taulak | `CREATE TABLE` | 11 taulak sortzeko (`Plana`, `Erabiltzailea`, `Edukia`, etab.). |
| 4 | Datu-mota | `INT` | Zenbaki osoak gordetzeko (`ID_Plan`, `Zenbakia`, `Iraupena_min`). |
| 5 | Datu-mota | `VARCHAR(zenbakia)` | Luzera aldakorreko testuak gordetzeko (`Izena VARCHAR(50)`, `E_maila VARCHAR(100)`). |
| 6 | Datu-mota | `DATE` / `DATETIME` | Data (`Hasiera_data DATE`) eta data+ordua (`Bistaratzea DATETIME`) gordetzeko. |
| 7 | Datu-mota | `ENUM(...)` | Aukera itxi batzuk soilik onartzeko (`ENUM('Seriea', 'Pelikula', 'Dokumentala')`). |
| 8 | Gakoak | `AUTO_INCREMENT` | ID zenbakia automatikoki `1, 2, 3...` igotzeko erregistro berri bakoitzean. |
| 9 | Gakoak | `PRIMARY KEY` | Errenkada bakoitza bakarka identifikatzeko (`ID_Plan`, edo `(ID_Rola, ID_Edukia)`). |
| 10 | Gakoak | `FOREIGN KEY ... REFERENCES` | Bi taula lotzeko (`FOREIGN KEY (ID_Plan) REFERENCES Plana(ID_Plan)`). |
| 11 | Murrizketak | `CONSTRAINT` | Murrizketa bati izen propioa emateko (`CONSTRAINT chk_harpidetza_datak ...`). |
| 12 | Murrizketak | `NOT NULL` | Eremu bat hutsik geratzea debekatzeko (`Izena VARCHAR(50) NOT NULL`). |
| 13 | Murrizketak | `UNIQUE` | Balio bikoiztuak saihesteko (`NAN`, `E_maila`, `Plana.Mota`). |
| 14 | Murrizketak | `CHECK` | Baldintza bat betetzea behartzeko (`Iraupena_min > 0`, `Amaiera_data > Hasiera_data`). |
| 15 | Integritatea | `ON DELETE RESTRICT` | Semeak dituen erregistro "aita" bat ezabatzea debekatzeko (`Plana`). |
| 16 | Integritatea | `ON DELETE CASCADE` / `ON UPDATE CASCADE` | Aita ezabatzean edo aldatzean semeak automatikoki ezabatu/eguneratzeko (`Rola`, `Ikusi`). |
| 17 | Datuak | `INSERT INTO ... VALUES` / `SELECT` | Tauletan hasierako 50 erabiltzaile, 60 eduki eta 2.500 ikustaldiak sartzeko. |

---

## 1.7. Transakzioak

### 1.7.1. Transakzioa, zer da?

**Transakzio bat:** Datu-basean elkarrekin lotutako SQL eragiketen multzo atomiko bat da: eragiketa guztiak ondo bukatzen badira, `COMMIT` bidez behin betiko gordetzen dira; baten batek huts egiten badu, `ROLLBACK` bidez denak desegiten dira, datu-basea egoera koherentean mantenduz (adibidez, eduki bat `Edukia`-n bakarrik gera ez dadin bere azpimotarik gabe).

Datu-basean **bi transakzio** erabili dira taula ezberdinetan datuak batera sartzeko:

### 1.7.2. Transakzioa (`Erabiltzailea` + `Rola` + `Harpidetza`)

```sql
START TRANSACTION;

INSERT INTO Erabiltzailea (Izena, Abizena, NAN, Mugikor_zenbakia, E_maila, ID_Plan)
VALUES ('Kimetz', 'Zubia', '90000051E', '699000051', 'kimetz.zubia@email.com', 3);

SET @nuevo_usuario_id = LAST_INSERT_ID();

INSERT INTO Rola (Izena, ID_Erabiltzailea)
VALUES ('Erabiltzailea', @nuevo_usuario_id);

INSERT INTO Harpidetza (Hasiera_data, Amaiera_data, ID_Plan)
VALUES ('2026-12-10', '2027-12-10', 3);

COMMIT;
```

### 1.7.3. Transakzioa (`Edukia` + `Pelikula` + `Ikusi`)

```sql
START TRANSACTION;

INSERT INTO Edukia (Izenburua, Mota)
VALUES ('Mendiaren Bihotza', 'Pelikula');

SET @nuevo_edukia_id = LAST_INSERT_ID();

INSERT INTO Pelikula (ID_Edukia, zuzendaria, Iraupena_min)
VALUES (@nuevo_edukia_id, 'Ane Munarriz', 114);

INSERT INTO Ikusi (ID_Rola, ID_Edukia, Bistaratzea)
VALUES (1, @nuevo_edukia_id, NOW());

COMMIT;
```

---

## 1.8. Prompt-a

Erronkak eskatzen duen gutxieneko datu-bolumena betetzeko (gutxienez 50 erabiltzaile, 50 eduki eta 50 ikustaldi), Adimen Artifiziala (IA) erabili dugu `INSERT` aginduak sortzeko, ondoren PowerShell eta XAMPPeko MySQL shell-aren bidez exekutatzeko.

### 1.8.1. Hasierako prompt-a (E/R diagramaren irudiarekin batera)

> *"Idatzi erronka2_db datu-basean datuak txertatzeko SQL INSERT sententziak, terminalean (XAMPP Shell / PowerShell) zuzenean exekutatu ahal izateko. Gutxienez 50 erabiltzaile, 50 eduki (serieak, pelikulak, dokumentalak eta kapituluak) eta erabiltzaile bakoitzeko 50 ikustaldi gehitu behar dira, erregistro guztietan gako nagusiak (PK) eta kanpo-gakoak (FK) betez. Ondoren, ereduaren E-R diagrama bidaliko dizut."*

### 1.8.2. Sortutako tablak

| TAULA | ERREGISTRO KOPURUA |
| :---: | :---: |
| **PLANA** | 3 |
| **HARPIDETZA** | 50 |
| **ERABILTZAILEA** | 50 |
| **ROLA** | 60 |
| **EDUKIA** | 60 (20 serie, 20 pelikula, 20 dokumental) |
| **SERIEA** | 20 |
| **PELIKULA** | 20 |
| **DOKUMENTALA** | 20 |
| **DENBORALDIAK** | 30 |
| **KAPITULUAK** | 60 |
| **IKUSI** | 2.500 (50 erabiltzaile bakoitzeko) |

![phpMyAdmin taulen laburpena](images/44_phpmyadmin_taulak_2.png)