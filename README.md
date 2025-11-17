mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)

mysql> create database escola;
Query OK, 1 row affected (0.20 sec)

mysql> use escola
Database changed
mysql> create table alunos(matricula int auto_increment not null primary key, nome varchar(255), idade int);
Query OK, 0 rows affected (0.52 sec)

mysql> create table cursos(id int auto_increment not null primary key, nome varchar(255), categoria varchar(255);
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' at line 1
mysql> create table cursos(id int auto_increment not null primary key, nome varchar(255), area varchar(255);
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' at line 1
mysql> create table cursos(id int auto_increment not null, nome varchar(255), categoria varchar(255);
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' at line 1
mysql> drop database escola;
Query OK, 1 row affected (0.45 sec)

mysql> create database escola;
Query OK, 1 row affected (0.16 sec)

mysql> use escola
Database changed
mysql> create table alunos(matricula int auto_icrement primary key, nome varchar(255) not null, idade int);
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'auto_icrement primary key, nome varchar(255) not null, idade int)' at line 1
mysql> create table alunos(matricula int auto_increment primary key, nome varchar(255) not null, idade int);
Query OK, 0 rows affected (0.57 sec)

mysql> create table cursos(id int auto_increment primary key, nome varchar(255) not null, categoria varchar(50);
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' at line 1
mysql> show tables;
+------------------+
| Tables_in_escola |
+------------------+
| alunos           |
+------------------+
1 row in set (0.00 sec)

mysql> desc alunos;
+-----------+--------------+------+-----+---------+----------------+
| Field     | Type         | Null | Key | Default | Extra          |
+-----------+--------------+------+-----+---------+----------------+
| matricula | int          | NO   | PRI | NULL    | auto_increment |
| nome      | varchar(255) | NO   |     | NULL    |                |
| idade     | int          | YES  |     | NULL    |                |
+-----------+--------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)

mysql> create table cursos(id int auto_increment primary key, nome  varchar(255) not null, categoria varchar(50));
Query OK, 0 rows affected (0.65 sec)

mysql> show tables;
+------------------+
| Tables_in_escola |
+------------------+
| alunos           |
| cursos           |
+------------------+
2 rows in set (0.00 sec)

mysql> insert into alunos(nome,idade) values
    -> ("Andréa", 25),
    -> ("Marcos", 23),
    -> ("Natália", 24),
    -> ("Cézar", 24),
    -> ("Helena",26);
Query OK, 5 rows affected (0.18 sec)
Records: 5  Duplicates: 0  Warnings: 0

mysql> desc alunos;
+-----------+--------------+------+-----+---------+----------------+
| Field     | Type         | Null | Key | Default | Extra          |
+-----------+--------------+------+-----+---------+----------------+
| matricula | int          | NO   | PRI | NULL    | auto_increment |
| nome      | varchar(255) | NO   |     | NULL    |                |
| idade     | int          | YES  |     | NULL    |                |
+-----------+--------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)

mysql> select * from alunos;
+-----------+---------+-------+
| matricula | nome    | idade |
+-----------+---------+-------+
|         1 | Andréa  |    25 |
|         2 | Marcos  |    23 |
|         3 | Natália |    24 |
|         4 | Cézar   |    24 |
|         5 | Helena  |    26 |
+-----------+---------+-------+
5 rows in set (0.00 sec)

mysql> insert into cursos(nome, categoria) values
    -> ("Engenharia", "Exatas"),
    -> ("Pedagogia", "Humanas"),
    -> ("Nutrição", "Saúde");
Query OK, 3 rows affected (0.18 sec)
Records: 3  Duplicates: 0  Warnings: 0

mysql> alter table alunos add email varchar(150);
Query OK, 0 rows affected (0.57 sec)
Records: 0  Duplicates: 0  Warnings: 0

mysql> select * from cursos;
+----+------------+-----------+
| id | nome       | categoria |
+----+------------+-----------+
|  1 | Engenharia | Exatas    |
|  2 | Pedagogia  | Humanas   |
|  3 | Nutrição   | Saúde     |
+----+------------+-----------+
3 rows in set (0.00 sec)

mysql> select nome,idade from alunos where idade >20;
+---------+-------+
| nome    | idade |
+---------+-------+
| Andréa  |    25 |
| Marcos  |    23 |
| Natália |    24 |
| Cézar   |    24 |
| Helena  |    26 |
+---------+-------+
5 rows in set (0.11 sec)

mysql> update alunos set nome = "Marcos" where email = "marcos123@gmail.com";
Query OK, 0 rows affected (0.00 sec)
Rows matched: 0  Changed: 0  Warnings: 0

mysql> select * from alunos;
+-----------+---------+-------+-------+
| matricula | nome    | idade | email |
+-----------+---------+-------+-------+
|         1 | Andréa  |    25 | NULL  |
|         2 | Marcos  |    23 | NULL  |
|         3 | Natália |    24 | NULL  |
|         4 | Cézar   |    24 | NULL  |
|         5 | Helena  |    26 | NULL  |
+-----------+---------+-------+-------+
5 rows in set (0.00 sec)

mysql> desc alunos;
+-----------+--------------+------+-----+---------+----------------+
| Field     | Type         | Null | Key | Default | Extra          |
+-----------+--------------+------+-----+---------+----------------+
| matricula | int          | NO   | PRI | NULL    | auto_increment |
| nome      | varchar(255) | NO   |     | NULL    |                |
| idade     | int          | YES  |     | NULL    |                |
| email     | varchar(150) | YES  |     | NULL    |                |
+-----------+--------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)

mysql> update alunos set id = 2 where email = "marcos123@gmail.com";
ERROR 1054 (42S22): Unknown column 'id' in 'field list'
mysql> update alunos set id=2 where email = "marcos123@gmail.com";
ERROR 1054 (42S22): Unknown column 'id' in 'field list'
mysql> select * from alunos;
+-----------+---------+-------+-------+
| matricula | nome    | idade | email |
+-----------+---------+-------+-------+
|         1 | Andréa  |    25 | NULL  |
|         2 | Marcos  |    23 | NULL  |
|         3 | Natália |    24 | NULL  |
|         4 | Cézar   |    24 | NULL  |
|         5 | Helena  |    26 | NULL  |
+-----------+---------+-------+-------+
5 rows in set (0.00 sec)

mysql> select nome,email from alunos;
+---------+-------+
| nome    | email |
+---------+-------+
| Andréa  | NULL  |
| Marcos  | NULL  |
| Natália | NULL  |
| Cézar   | NULL  |
| Helena  | NULL  |
+---------+-------+
5 rows in set (0.00 sec)

mysql> update alunos id < 6 where email "123321@gmail.com";
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '< 6 where email "123321@gmail.com"' at line 1
mysql> select email from alunos;
+-------+
| email |
+-------+
| NULL  |
| NULL  |
| NULL  |
| NULL  |
| NULL  |
+-------+
5 rows in set (0.00 sec)

mysql> insert into alunos(email) values
    -> ("1234321@gmail.com");
ERROR 1364 (HY000): Field 'nome' doesn't have a default value
mysql> update alunos set email = "marcos123@gmail.com" where matricula = 2;
Query OK, 1 row affected (0.20 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> select * from alunos;
+-----------+---------+-------+---------------------+
| matricula | nome    | idade | email               |
+-----------+---------+-------+---------------------+
|         1 | Andréa  |    25 | NULL                |
|         2 | Marcos  |    23 | marcos123@gmail.com |
|         3 | Natália |    24 | NULL                |
|         4 | Cézar   |    24 | NULL                |
|         5 | Helena  |    26 | NULL                |
+-----------+---------+-------+---------------------+
5 rows in set (0.00 sec)

mysql> create table matriculas
    -> (id_aluno int not null,
    -> id_curso int not null,
    -> foreign key (id_aluno) references alunos(matricula),
    -> foreign key (id_curso) references cursos(id));
Query OK, 0 rows affected (1.49 sec)

mysql> desc table matriculas;
+----+-------------+------------+------------+------+---------------+------+---------+------+------+----------+-------+
| id | select_type | table      | partitions | type | possible_keys | key  | key_len | ref  | rows | filtered | Extra |
+----+-------------+------------+------------+------+---------------+------+---------+------+------+----------+-------+
|  1 | SIMPLE      | matriculas | NULL       | ALL  | NULL          | NULL | NULL    | NULL |    1 |   100.00 | NULL  |
+----+-------------+------------+------------+------+---------------+------+---------+------+------+----------+-------+
1 row in set, 1 warning (0.00 sec)

mysql> desc matriculas;
+----------+------+------+-----+---------+-------+
| Field    | Type | Null | Key | Default | Extra |
+----------+------+------+-----+---------+-------+
| id_aluno | int  | NO   | MUL | NULL    |       |
| id_curso | int  | NO   | MUL | NULL    |       |
+----------+------+------+-----+---------+-------+
2 rows in set (0.00 sec)

mysql> insert into matriculas(id_aluno, id_curso) values
    -> (1,3),
    -> (2,1),
    -> (3,2),
    -> (4,1),
    -> (5,2);
Query OK, 5 rows affected (0.42 sec)
Records: 5  Duplicates: 0  Warnings: 0

mysql> select * from matriculas;
+----------+----------+
| id_aluno | id_curso |
+----------+----------+
|        1 |        3 |
|        2 |        1 |
|        3 |        2 |
|        4 |        1 |
|        5 |        2 |
+----------+----------+
5 rows in set (0.00 sec)

mysql> select alunos.nome as aluno,
    -> cursos.nome as curso
    -> from matriculas
    -> inner join alunos on
    -> matriculas.id_aluno = alunos.matricula
    -> inner join cursos on
    -> matriculas.id_curso = cursos.id;
+---------+------------+
| aluno   | curso      |
+---------+------------+
| Marcos  | Engenharia |
| Cézar   | Engenharia |
| Natália | Pedagogia  |
| Helena  | Pedagogia  |
| Andréa  | Nutrição   |
+---------+------------+
5 rows in set (0.01 sec)

mysql> select a.id_aluno,
    -> a.nome as aluno,
    -> c.nome as curso,
    -> from alunos a
    -> left join matriculas m on m.id_aluno = a.id_aluno
    -> left join cursos c on c.id_curso = m.id_curso;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'from alunos a
left join matriculas m on m.id_aluno = a.id_aluno
left join curso' at line 4
mysql> select a.id_aluno,
    -> a.nome as alunos,
    -> c.nome as cursos,
    -> from alunos a
    -> left join matriculas m on m.id_aluno = a.id_aluno
    -> left join cursos c on c.id_curso = m.id_curso;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'from alunos a
left join matriculas m on m.id_aluno = a.id_aluno
left join curso' at line 4
mysql> select a.matricula,
    -> a.nome as aluno,
    -> c.nome as curso,
    -> from alunos a left join matriculas m
    -> on m.id_aluno = a.matricula
    -> left join cursos c
    -> on c.id = m.id_curso;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'from alunos a left join matriculas m
on m.id_aluno = a.matricula
left join curso' at line 4
mysql> select a.matricula,
    -> a.nome as aluno,
    -> c.nome as curso
    -> from alunos a left join matriculas m
    -> on m.id_aluno = a.matricula
    -> left join cursos c
    -> on c.id = m.id_curso;
+-----------+---------+------------+
| matricula | aluno   | curso      |
+-----------+---------+------------+
|         1 | Andréa  | Nutrição   |
|         2 | Marcos  | Engenharia |
|         3 | Natália | Pedagogia  |
|         4 | Cézar   | Engenharia |
|         5 | Helena  | Pedagogia  |
+-----------+---------+------------+
5 rows in set (0.00 sec)

mysql> select c.nome as curso,
    -> count(m.id_aluno) as total_alunos
    -> from cursos c
    -> left join matriculas m on m.id_curso = c.id
    -> group by c.id c.nome;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'c.nome' at line 5
mysql> select c.nome as cursos,
    -> count(m.id_aluno) as total_alunos
    -> from cursos c
    -> left join matriculas m on m.id_curso = c.id
    -> group by c.id c.nome;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'c.nome' at line 5
mysql> select c.nome as curso,
    -> count(m.id_aluno) as total_alunos
    -> from cursos c
    -> left join matriculas m on m.id_curso = c.id
    -> group by c.id c.nome;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'c.nome' at line 5
mysql> select c.nome as curso,
    -> count(m.id_aluno) as total_alunos
    -> from curso c
    -> left join matriculas m on m.id_curso = c.id
    -> group by c.id c.nome;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'c.nome' at line 5
mysql> select c.id,
    -> c.nome as curso,
    -> count(m.id_aluno) as total_alunos
    -> from from cursos c
    -> left join matriculas m
    -> on m.id_curso = c.id
    -> group by c.id, c.nome;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'from cursos c
left join matriculas m
on m.id_curso = c.id
group by c.id, c.nome' at line 4
mysql> select c.nome as curso,
    -> count(m.id_aluno) as total_alunos
    -> from cursos c
    -> left join matriculas m on m.id_curso = c.id
    -> group by c.nome;
+------------+--------------+
| curso      | total_alunos |
+------------+--------------+
| Engenharia |            2 |
| Pedagogia  |            2 |
| Nutrição   |            1 |
+------------+--------------+
3 rows in set (0.00 sec)

mysql> select c.id,
    -> c.nome as curso,
    -> count(m..id_aluno) as total_alunos
    -> from cursos c
    -> join matriculas m
    -> on m.id_curso = c.id
    -> group by c.id,c.nome
    -> having count(m.id_aluno)>=2;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '.id_aluno) as total_alunos
from cursos c
join matriculas m
on m.id_curso = c.id
' at line 3
mysql> select c.id,
    -> c.nome as curso,
    -> count(m.id_aluno) as total_alunos
    -> from cursos c
    -> join matriculas m
    -> on m.id_curso = c.id
    -> group by c.id,c.nome
    -> having count(m.id_aluno)>=2;
+----+------------+--------------+
| id | curso      | total_alunos |
+----+------------+--------------+
|  1 | Engenharia |            2 |
|  2 | Pedagogia  |            2 |
+----+------------+--------------+
2 rows in set (0.00 sec)

mysql> select a.nome as aluno,
    -> c.nome as curso,
    -> c.categoria
    -> from alunos a
    -> join matriculas m
    -> on m.id_aluno = a.matricula
    -> join cursos c
    -> on c.id = m.id_curso
    -> where a.idade > 20
    -> and c.categoria = 'Exatas'
    -> order by a.nome;
+--------+------------+-----------+
| aluno  | curso      | categoria |
+--------+------------+-----------+
| Cézar  | Engenharia | Exatas    |
| Marcos | Engenharia | Exatas    |
+--------+------------+-----------+
2 rows in set (0.00 sec)

mysql>
