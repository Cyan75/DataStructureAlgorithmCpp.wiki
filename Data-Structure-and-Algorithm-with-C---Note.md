<html>

<head>
    <h1>Data Structure and Algorithm with C++ Note</h1>
</head>

<body>
    <h2> 2. Object-Oriented Design</h2>
    <h3> 2-1. Object-Oriented Design Principle</h3>
    <ul>
        <li>Abstraction: ADT(Abstract Data Type) specifies what each opertion does but not how it does ot</li>
        <li>Encapsulation: different components of a software system should not reveal the internal details of their
            respective implementations.</li>
        <li>Modularity: different components of a software system are divided into separate functional units.</li>
    </ul>
    <h3> 2-2. Inheritance and Polymorphism</h3>
    <ul>
        <li>Constructor and Distructor</li>
        <ul>
            <li><b> initialiser list </b></li>
            <code> Person::Person(const string& nm, const string& id): name(nm), idNum(id){ }</code>
            <br>
            <li><b><u> initialise the base class constructor</u>, and the derived class constructor</b></li>
            <code>Student::Student(const string& nm, const string& id, const string& maj, int year) : <u>Person(nm, id)</u>, major(maj), gradYear(year) { }</code>
            <br>
        </ul>
        <li>Dynamic Instantiation? the base class distructor is automatically called</li>
        <code>Student* s = new Student("Carol", "34-927", "Physics", 2014);</code>
        <br><code>delete s;</code>
        <br>calls <code>~Student()</code> and then, calls <code>~Person()</code>
        <li>Static Binding: scope follows obj's <u>declared</u> type</li>
        <code style="display:block; white-space:pre-wrap">
            Person* pp[10];</code>
        <br><code>pp[0] = new Person(...);</code>
        <br><code>pp[1] = new Student(...);</code>
        <ul>
            <li>both <code>pp[0]->someMethod(...)</code> and <code>pp[1]->someMethod(...)</code> call
                <code>Person::someMethod(...)</code>
            </li>
        </ul>
        <li>Dynamic Binding: use virtual functions</li>
        <code style="display:block; white-space:pre-wrap">
            Person* pp[10];</code>
        <br><code>pp[0] = new Person(...);</code>
        <br><code>pp[1] = new Student(...);</code>
        <ul>
            <li><code>pp[0]->someVirtualFunction(...)</code> calls <code>Person::someVirtualFunction(...)</code>
                <br> while <code>pp[1]->someVirtualFunction(...)</code> calls
                <code> Student::someVirtualFunction(...)</code>
            </li>
        </ul>
        <ul>
            <li>Virtual Destructor: a proper destructor should deallocate each obj.</li>
            <u>If a base class defines any virtual functions, it should define a virtual destructor, even if it is
                empty.</br></u>
        </ul>
    </ul>


    <!--Template
    <h3> Template </h3>
    <ul>
        <li></li>
        <ul>
            <li><i>item1-italic</i></li>
            <li><u>item2-underline</u></li>
            <li><b>item3-bold</b></li>
        </ul>
        <li>
            <p></p>
        </li>
    </ul>
    <ol>
        <li>item1</li>
        <li>item2</li>
        <li>item3</li>
    </ol>
    -->
</body>




</html>