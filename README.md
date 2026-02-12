# DATABASE-DESIGN-USING-CONCEPTUAL-MODELING-ER-EER---TOP-DOWN-APPROACH-
# AIM: 
To draw ER and EER diagrams for your database and how to map them into relational schemas 
Drawing ER and EER diagrams 
## Below points show how to go about creating an ER diagram 
❖ Identify all the entities in the system. An entity should appear only once in a particular 
diagram. Create rectangles for all entities and name them properly. 
❖ Identify relationships between entities. Connect them using a line and add a diamond in the 
middle describing the relationship. 
❖ Add attributes for entities. Give meaningful attribute names so they can be understood easily. 
❖ Mark the cardinalities and participation between the entities. 
Example of ER diagrams


<img width="565" height="327" alt="image" src="https://github.com/user-attachments/assets/a0fd1720-fb1d-4544-bcc0-f909912dadb5" />


## Below points show how to draw EER diagrams 
❖ As in drawing ER diagrams first, we have to identify all entities. 
After we found entities from the scenario you should check whether those entities have sub-entities. 
If so you have to mark sub-entities in your diagram. 
Dividing entities into sub-entities we called as specialization. And combining sub-entities to one entity 
is called a generalization.


<img width="317" height="517" alt="image" src="https://github.com/user-attachments/assets/66161892-978f-4968-8eb8-e5dd3432001a" />


❖ Then you have to identify relationships between entities and mark them. 
❖ Add attributes for entities. Give meaningful attribute names so they can be understood easily. 
❖ Mark the cardinalities and participation 
If it is an EER diagram you have to add a few to your diagram. 
Here also we have to check whether sub-entities totally depend on the main entity or not. And 
you should mark it. 
If all members in the super class (main entity) participate in either one subclass it is known as 
total participation. It marks by double lines.


<img width="498" height="253" alt="image" src="https://github.com/user-attachments/assets/a659676e-502c-49d6-a429-f161a4ccfcdf" />


If at least one member in the super class does not participate in subclass it is known as partial 
participation. It is denoted by one single line. 


<img width="626" height="323" alt="image" src="https://github.com/user-attachments/assets/43305d8f-0b30-45b0-9452-ea858baf4e9e" />


If all the members in the superclass participate for only one subclass it is known as disjoint and denoted 
by “d”. If all the members in the superclass participate in more than one subclass it is known as overlap 
and denoted by “o”. 
## Mapping ER and EER diagrams into relational schemas 
### Mapping ER diagrams into relational schemas: 
❖ Mapping strong entities. 
❖ Mapping weak entities. 
❖ Map binary one-to-one relations. 
❖ Map binary one-to-many relations 
❖ Map binary many-to-many relations. 
❖ Map multivalued attributes. 
❖ Map N-ary relations 
1.  Mapping strong entities
2. Mapping weak entities


<img width="457" height="243" alt="image" src="https://github.com/user-attachments/assets/65741339-39dd-47b9-858c-127fa90b855d" />


Above it shows an ER diagram with its relationships. You can see there are two strong entities 
with relationships and a weak entity with a weak relationship.  
When you going to make a relational schema first you have to identify all entities with their attributes. 
You have to write attributes in brackets as shown below. Definitely you have to underline the primary 
keys. In the above DEPENDENT is a weak entity. To make it strong go through the weak relationship 
and identify the entity which connects with this. Then you have written that entity’s primary key inside 
the weak entity bracket. 
Then you have to map the primary key to where you took from as shown below.


<img width="367" height="162" alt="image" src="https://github.com/user-attachments/assets/479f0740-a979-4b0f-8b37-f890a313d1f7" />


# 3. Map binary one to one relations 
Let’s assume that the relationship between CUSTOMER and CARD is one to one. There are three 
occasions where one to one relations take place according to the participation constraints. 
I. Both sides have partial participation.


<img width="533" height="247" alt="image" src="https://github.com/user-attachments/assets/9fcd878a-a48b-4981-814f-384ff25dbd97" />


When both sides have partial participation you can send any of the entity’s primary key to others. 
At the same time, if there are attributes in the relationship between those two entities, it is also 
sent to other entity as shown above. 
So, now let us see how we write the relational schema.


<img width="531" height="97" alt="image" src="https://github.com/user-attachments/assets/d2685a02-a7c5-4559-a7b2-fd12825e5f16" />


Here you can see I have written CUSTID and STARTDATE inside the CARD table. Now 
you have to map CUSTID from where it comes. That’s it. 
II. One side has partial participation.

<img width="568" height="223" alt="image" src="https://github.com/user-attachments/assets/1aa8039d-472a-46db-8554-39def75dcfe8" />


You can see between the relationship and CARD entity it has total participation. 
When there is total participation definitely the primary of others comes to this. And also if there are 
attributes in the relationship it also comes to total participation side. 
Then you have to map them as below.


<img width="360" height="91" alt="image" src="https://github.com/user-attachments/assets/598641d6-8cab-4af0-b5b1-8bf1c5d6f2f6" />


III. Both sides have total participation


<img width="495" height="207" alt="image" src="https://github.com/user-attachments/assets/979296d3-06a0-4d14-afdf-338354530054" />


If both sides have total participation you need to make a new relationship with a suitable name 
and merge entities and the relationship. 
Following it shows how we should write the relation.


<img width="526" height="32" alt="image" src="https://github.com/user-attachments/assets/9cf39dac-51fc-46d9-b5be-2063b3224d0e" />


# 4. Map binary one-to-many relations 


<img width="392" height="175" alt="image" src="https://github.com/user-attachments/assets/251515d1-a11f-437e-882d-618961290493" />


If it is one-to-many, always to the many side other entities' primary keys and the attributes in the 
relationship go to the many side. No matter about participation. And then you have to map the primary 
key. 


<img width="447" height="110" alt="image" src="https://github.com/user-attachments/assets/bae2610b-38c6-45d5-a954-f1c035cbf78e" />


# 5. Map binary many to many relations. 


<img width="512" height="209" alt="image" src="https://github.com/user-attachments/assets/c1b14661-e0e4-4ee2-82cb-c1b55fe59a0c" />


If it is many to many relations, you should always make a new relationship with the name of the 
relationship between the entities. 
And there you should write both primary keys of the entities and attributes in the relationship and map 
them to the initials as shown below.


<img width="297" height="144" alt="image" src="https://github.com/user-attachments/assets/05ca62de-5152-4f42-afa3-25cd6b983664" />


# 6. Map multivalued attributes.


<img width="416" height="149" alt="image" src="https://github.com/user-attachments/assets/81443dcc-08f9-4a28-8510-e70143eef676" />


If there are multivalued attributes you have to make a new relationship with a suitable name and 
write the primary key of the entity which belongs to the multivalued attribute and also the name of the 
multivalued attribute as shown below.


<img width="330" height="67" alt="image" src="https://github.com/user-attachments/assets/9ac01b6b-6a13-4e1a-bdf5-8b6d26e518fd" />


7. Map N-ary relations. 
First, let us consider unary relationships. We categorized them into two. 
I. one-to-one and one to many relations.


<img width="453" height="251" alt="image" src="https://github.com/user-attachments/assets/ca295ec9-18c4-4289-bd11-53af8f133a69" />


If it is unary and one to one or one to many relations, you do not need to make a new relationship you just 
want to add a new primary key to the current entity as shown below and map it to the initial. For example, 
in the above diagram, the employee is supervised by the supervisor. Therefore, we need to make a new 
primary key as SID and map it to EMPID. Because of SID also an EMPID.


<img width="374" height="78" alt="image" src="https://github.com/user-attachments/assets/45a74e17-0440-4b3d-b399-16fb56980e3d" />


II. many-to-many relations. 

<img width="335" height="218" alt="image" src="https://github.com/user-attachments/assets/01db9a66-f3e5-4f3e-ab81-b450a4c8aee0" />

If it is unary and many to many relations, you need to make a new relationship with a suitable 
name. Then you have to give it a proper primary key and it should map to where it comes as shown 
below. 


<img width="461" height="90" alt="image" src="https://github.com/user-attachments/assets/f22b9e25-2e1f-4ce8-ac17-62b5545d5ca6" />


<img width="501" height="301" alt="image" src="https://github.com/user-attachments/assets/5bc71924-a893-4443-9bf2-783a097e6908" />


There are four ways to draw relational schema for an EER. You have to choose the most 
suitable one. In the end, I'll give you the guidelines on how to choose the best and most suitable way. 
First method


<img width="329" height="122" alt="image" src="https://github.com/user-attachments/assets/36de145c-571b-425e-9d76-0034505434dc" />


Here we write separate relations to all superclass entities and subclass entities. And here we 
have to write the superclass entities' primary key to all subclass entities and then map them as shown 
above. Note that we write only the attributes belongs to each entity. 
Second method


<img width="350" height="61" alt="image" src="https://github.com/user-attachments/assets/11558a1a-937a-48ae-88c1-b492d8ba7cb1" />


Here we do not write the superclass entity but in each subclass entity, we write all attributes that are 
in superclass entity.
Third method 


<img width="430" height="33" alt="image" src="https://github.com/user-attachments/assets/aef820eb-75e0-4eda-bd67-8c1e5dce9c5d" />


Here we write only the superclass entity and write all the attributes which belong to subclass 
entities. Specialty in here is that to identify that PERSON is an EMPLOYEE or STUDENT we add a 
column as PERSONTYPE. After the table creates we can mark as a STUDENT or EMPLOYEE. 
 
Fourth method


<img width="521" height="48" alt="image" src="https://github.com/user-attachments/assets/1a26d47b-c72f-4e6c-89c2-e113c74c2f34" />

# RESULT: 


Thus, the database design using conceptual modelling is completed successfully
