# Practical-Test.sql

create database exam;
use exam;

create table departments (
department_id int primary key,
department_name varchar(100)
);

insert into departments values
(1,'computer science'),
(2,'information technology'),
(3,'artificial intelligence'),
(4,'mechanical engineering'),
(5,'civil engineering');

create table students (
student_id int primary key,
name varchar(100),
dob date,
gender varchar(20),
email varchar(100) unique,
phone_number varchar(15),
address varchar(100),
admission_date date,
department_id int,
foreign key (department_id) references departments(department_id)
);

insert into students values
(1,'darshil patel','2007-05-12','male','darshil@gmail.com','9876543210','surat','2026-06-10',1),
(2,'rahul shah','2006-08-15','male','rahul@gmail.com','9876543211','ahmedabad','2026-06-11',2),
(3,'priya mehta','2007-02-20','female','priya@gmail.com','9876543212','vadodara','2026-06-12',3),
(4,'amit desai','2006-11-25','male','amit@gmail.com','9876543213','surat','2026-06-13',4),
(5,'neha joshi','2007-04-18','female','neha@gmail.com','9876543214','rajkot','2026-06-14',5);

create table faculty (
faculty_id int primary key,
name varchar(100),
email varchar(100),
phone_number varchar(15),
department_id int,
years_experience int,
foreign key (department_id) references departments(department_id)
);

insert into faculty values
(1,'raj patel','raj@gmail.com','9876500001',1,8),
(2,'amit shah','amit.faculty@gmail.com','9876500002',2,3),
(3,'priya desai','priya.faculty@gmail.com','9876500003',3,10),
(4,'rahul joshi','rahul.faculty@gmail.com','9876500004',4,6),
(5,'neha mehta','neha.faculty@gmail.com','9876500005',5,4);

create table courses (
course_id int primary key,
course_name varchar(100),
faculty_id int,
foreign key (faculty_id) references faculty(faculty_id)
);

insert into courses values
(101,'database management system',1),
(102,'computer networks',2),
(103,'python programming',3),
(104,'engineering mathematics',4),
(105,'web development',5);

create table enrollments (
enrollment_id int primary key,
student_id int,
course_id int,
enrollment_date date,
foreign key (student_id) references students(student_id),
foreign key (course_id) references courses(course_id)
);

insert into enrollments values
(1,1,101,'2026-06-20'),
(2,2,102,'2026-06-21'),
(3,3,103,'2026-06-22'),
(4,4,104,'2026-06-23'),
(5,5,105,'2026-06-24');

create table attendance (
attendance_id int primary key,
student_id int,
course_id int,
attendance_date date,
status varchar(20),
foreign key (student_id) references students(student_id),
foreign key (course_id) references courses(course_id)
);

insert into attendance values
(1,1,101,'2026-07-01','present'),
(2,2,102,'2026-07-01','absent'),
(3,3,103,'2026-07-01','late'),
(4,4,104,'2026-07-02','present'),
(5,5,105,'2026-07-02','absent');

create table grades (
grade_id int primary key,
student_id int,
course_id int,
marks_obtained int,
foreign key (student_id) references students(student_id),
foreign key (course_id) references courses(course_id)
);

insert into grades values
(1,1,101,85),
(2,2,102,65),
(3,3,103,92),
(4,4,104,78),
(5,5,105,45);

/* CRUD opretion */
insert into students values (6,'manav shah','2007-09-15','male','manav@gmail.com','9876543220','surat','2026-09-15',1);
insert into faculty values (6,'jay patel','jay@gmail.com','9876500006',1,6);
insert into courses values (106,'sql programming',6);
insert into enrollments values (6,6,106,'2026-09-20');
update students set phone_number='8523214569',address='ahmedabad' where student_id=6;
delete from enrollments where student_id=6;
delete from students where student_id=6;	

/*clauses*/
select students.name,departments.department_name from students join departments on students.department_id=departments.department_id where departments.department_name='computer science';
select students.name,grade.marks_obtained from students join grades on studentes.student_id=grade.student_id order by grade.marks_obtained desc;
select students.name,grade.marks_obtained from students join grades on students.student_id=grades.student_id where grades.marks_obtained<40 and studentes.student_id in (select student_id from attendance group by student_id,course_id having sum(status='present')/count(*)*100<50);
select distinct studentes.name from students left join grades on studentes.student_id=grades.student_id left join attendance a on studentes.student_id=attendance.student_id group by students.student_id,students.name having max(grades.marks_obtained)>90 or (count(attendance.attendance_id)>0 and sum(attendance.status='present')=count(attendance.attendance_id));
select faculty.name from faculty left join courses on faculty.faculty_id=courses.faculty_id where courses.course_id is null;

/*opreters*/
select studentes.name,grades.marks_obtained from students join grades on students.student_id=grades.student_id where grades.marks_obtained<40 and studentes.student_id in (select student_id from attendance group by student_id,course_id having sum(status='present')/count(*)*100<50);
select distinct studentes.name from students left join grades on studentes.student_id=grades.student_id left join attendance on studentes.student_id=attendance.student_id group by studentes.student_id,studentes.name having max(grades.marks_obtained)>90 or (count(attendance.attendance_id)>0 and sum(attendance.status='present')=count(attendance.attendance_id));
select faculty.name from faculty left join courses on faculty.faculty_id=courses.faculty_id where courses.course_id is null;

/*sorting and groping*/
select * from students order by name asc;
select departments.department_name,count(students.student_id) from departments left join students on departments.department_id=students.department_id group by departments.department_id,departments.department_name;
select courses.course_name,avg(grades.marks_obtained) as average_marks from courses left join grades on courses.course_id=g.course_id group by courses.course_id,courses.course_name;


/* Aggregate Functions */

select student_id,avg(case when status='present' then 100 else 0 end) from attendance group by student_id;

select courses.course_name,max(grades.marks_obtained),min(grades.marks_obtained) from courses join grades on courses.course_id=grades.course_id group by courses.course_id,courses.course_name;

select departments.department_name,count(students.student_id) from departments left join students on departments.department_id=students.department_id group by departments.department_id,departments.department_name;


/* Joins */

select students.name,departments.department_name from students inner join departments on students.department_id=departments.department_id;

select faculty.name,departments.department_name from faculty inner join departments on faculty.department_id=departments.department_id;

select courses.course_name,faculty.name from courses left join faculty on courses.faculty_id=faculty.faculty_id;

select students.name from students left join grades on students.student_id=grades.student_id where grades.grade_id is null;


/* Subqueries */

select name from students where student_id in (select student_id from grades where marks_obtained>(select avg(marks_obtained) from grades));

select course_name from courses where faculty_id in (select faculty_id from faculty where years_experience>=5);

select student_id,count(*) as total_courses from enrollments group by student_id having count(*)>1;

select name from students where student_id in (select student_id from grades where marks_obtained=(select max(marks_obtained) from grades));

select student_id from attendance group by student_id,course_id having sum(status='present')/count(*)*100<50;


/* String Functions */

select upper(name) from students;

select lower(name) from students;

select trim(name) from students;

select name,length(name) as name_length from students;

select concat(name,' - ',address) from students;
