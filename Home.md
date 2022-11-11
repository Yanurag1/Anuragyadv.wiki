Welcome to the Anuragyadv wiki!

######################################################################################################################################


import mysql.connector
mydb = mysql.connector.connect( host = "localhost", user = "root", password = "12345" ,database="yadav")
admin = mydb.cursor()



b = "INSERT INTO yadav (name,address,class,section,gender) VALUES (%s,%s,%s,%s,%s)"
c = [
    ('Anurag','civil_line','12','E1','M'),
    ('Jerry','civil_line','12','E1','M'),
    ('Shashwat','civil_line','12','E1','M'),
    ('Deepesh','civil_line','12','E1','M'),
    ('bhola','civil_line','12','E1','M'),
    ('badal','civil_line','12','E1','M'),
    ('bauva','civil_line','12','E1','M'),
    ('shiva','civil_line','12','E1','M'),
    ('ram','civil_line','12','E1','M'),
    ('shyam','civil_line','12','E1','M'),
    ('harry','civil_line','12','E1','M'),
    ('potter','civil_line','12','E1','M'),
    ('carry','civil_line','12','E1','M'),
    ('jerry','civil_line','12','E1','M'),
    ('shairi','civil_line','12','E1','M'),
    ('neelam','civil_line','12','E1','F'),
    ('sheelam','civil_line','12','E1','F'),
    ('rishiraj','civil_line','12','E1','M'),
    ('RAJ','civil_line','12','E1','M'),
    ('RAJu','civil_line','12','E1','M')

]
admin.executemany(b,c)
mydb.commit()
print(admin.rowcount," Record inserted.")


    

