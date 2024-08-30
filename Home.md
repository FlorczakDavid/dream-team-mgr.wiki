# 1. Conception et modélisation de la base de données
## Dictionnaires des données

### Entité : project

| Attribute | Type | Length/ accuracy | Mandatory | Exemple |
|---|---|---|---|---|
| Name | Text | 200 | Yes | Super project |
| **Unique internal identifier** | Text | 100 | Yes | PRO-123 |
| Start Date(production release date) | Date | Year-Month-Day | Yes | 2024-08-27 | 
| Description | Text | 5000 | No | amazing project |

### Entité : languages and technologies

| Attribute | Type | Length/ accuracy | Mandatory | Exemple |
|---|---|---|---|---|
| **Name** | Text | 50 | Yes | Java |

### Modèle Conceptuel des Données (MCD) 
![image](https://github.com/user-attachments/assets/596841ac-700f-4de3-98a9-3da98f742359)

### Modèle Logique des Données Relationnelle (MLD-R)
![image](https://github.com/user-attachments/assets/6e980e22-ccab-432c-b5e8-f341bc021c5d)

### Modèle Physique des Données (MPD)
```sql
CREATE TABLE t_projects(
   project_name VARCHAR(200),
   project_unique_internal_identifier VARCHAR(100),
   project_start_date DATE,
   project_description VARCHAR(5000),
   CONSTRAINT t_projects_pkey PRIMARY KEY(p_unique_internal_identifier)
);

CREATE TABLE t_languages_technologies(
   lang_tech_name VARCHAR(50),
   CONSTRAINT t_languages_technologies_pkey PRIMARY KEY(lang_tech_name)
);

CREATE TABLE t_use(
   project_unique_internal_identifier VARCHAR(100),
   lang_tech_name VARCHAR(50)
);
```
## Implémentation de la base de données

### Script DDL de la mise en place de la base de données
```sql
DROP TABLE IF EXISTS t_use;
DROP TABLE IF EXISTS t_languages_technologies;
DROP TABLE IF EXISTS t_projects;

CREATE TABLE t_projects(
  	project_id INT GENERATED ALWAYS AS IDENTITY,
   	project_name VARCHAR(200) NOT NULL,
   	project_unique_internal_identifier VARCHAR(100) NOT NULL,
   	project_start_date DATE NOT NULL,
   	project_description VARCHAR(5000),
   	CONSTRAINT t_projects_ukey UNIQUE(project_unique_internal_identifier),
   	CONSTRAINT t_projects_pkey PRIMARY KEY(project_id)
);

CREATE TABLE t_languages_technologies(
	lang_tech_id INT GENERATED ALWAYS AS IDENTITY,
   	lang_tech_name VARCHAR(50) NOT NULL,
   	CONSTRAINT t_languages_technologies_ukey UNIQUE(lang_tech_name),
   	CONSTRAINT t_languages_technologies_pkey PRIMARY KEY(lang_tech_id)
);

CREATE TABLE t_use(
	--use_id INT GENERATED ALWAYS AS IDENTITY,
	project_id INT,
	lang_tech_id INT,
	--CONSTRAINT t_use_pkey PRIMARY KEY(use_id),
	CONSTRAINT t_use_pkey PRIMARY KEY(project_id, lang_tech_id),
	CONSTRAINT t_use_ukey UNIQUE(project_id, lang_tech_id),
	CONSTRAINT t_use_porject_id_fkey FOREIGN KEY(project_id) REFERENCES t_projects(project_id),
	CONSTRAINT t_use_lang_tech_id_fkey FOREIGN KEY(lang_tech_id) REFERENCES t_languages_technologies(lang_tech_id)
);

```


### Script DML d'initialisation des données
```sql
DELETE FROM t_projects;
DELETE FROM t_languages_technologies;

INSERT INTO t_projects(project_name, project_unique_internal_identifier , project_start_date , project_description) VALUES ('Amazing project', 'PRO-123', '2024-8-27'::Date, 'Amazing project by dream team');

INSERT INTO t_languages_technologies(lang_tech_name) VALUES ('JAVA');
```
_complete the DML like so:_    
_Use the **UNIQUE** fonctional ids (project_unique_internal_identifier and lang_tech_name) to get the technical ids from the tables_  
_ex: INSERT INTO t_use_  
    _SELECT project_id FROM t_projects_  
    _WHERE project_unique_internal_identifier (...);_

