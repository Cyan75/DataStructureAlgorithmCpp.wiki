<html>

<head>
    <h1>Data Structure and Algorithm with C++ Note</h1>
</head>

<body>
    <h2> 2. Object-Oriented Design</h2>
    <p>Inheritance, polymorphism, and function overloading support reusable software.</p>
    <h3> 2-1. Object-Oriented Design Principle</h3>
    <ul>
        <li>Abstraction: ADT(Abstract Data Type) specifies what each opertion does but not how it does ot</li>
        <li>Encapsulation: different components of a software system should not reveal the internal details of their
            respective implementations.</li>
        <li>Modularity: different components of a software system are divided into separate functional units.</li>
    </ul>
    <h3> 2-2. Inheritance and Polymorphism</h3>
    <ol>
        <li>Constructor and Distructor
            <ul>
                <li><b> initialiser list </b></li>
                <code> Person::Person(const string& nm, const string& id): name(nm), idNum(id){ }</code>
                <br>
                <li><b><u> initialise the base class constructor</u>, and the derived class constructor</b></li>
                <code>Student::Student(const string& nm, const string& id, const string& maj, int year) : <u>Person(nm, id)</u>, major(maj), gradYear(year) { }</code>
            </ul>
        </li>
        <li>Dynamic Instantiation? the base class distructor is automatically called
            <div><code> Student* s = new Student("Carol", "34-927", "Physics", 2014);</code>
                <br><code>delete s;</code>
                <ul>
                    <li>calls <code>~Student()</code> and then, calls <code>~Person()</code></li>
                </ul>
            </div>
        </li>
        <li>Static Binding: scope follows obj's <u>declared</u> type
            <div><code>Person* pp[10];</code>
                <br><code>pp[0] = new Person(...);</code>
                <br><code>pp[1] = new Student(...);</code>
            </div>
            <ul>
                <li>both <code>pp[0]->someMethod(...)</code> and <code>pp[1]->someMethod(...)</code> call
                    <code>Person::someMethod(...)</code>
                </li>
            </ul>
        </li>
        <li>Dynamic Binding: use of <b>virtual functions</b>
            <div><code>
            Person* pp[10];</code>
                <br><code>pp[0] = new Person(...);</code>
                <br><code>pp[1] = new Student(...);</code>
            </div>
            <ul>
                <li><code>pp[0]->someVirtualFunction(...)</code> calls <code>Person::someVirtualFunction(...)</code>
                    <br> while <code>pp[1]->someVirtualFunction(...)</code> calls
                    <code> Student::someVirtualFunction(...)</code>
                </li>
                <li>Virtual Destructor: a proper destructor should deallocate each obj.
                    <u>If a base class defines any virtual functions, it should define a virtual destructor, even if it
                        is empty.</br></u>
                </li>
            </ul>
        </li>
        <li>Polymorphism: a variable(pointer) takes different types
            <ul>
                <li> For a base class S and its derived class T, a pointer <code>S* p</code> can point to any obj
                    belongs to T.</li>
                <li> For a virtual member function a() and pointer <code>p</code> points to an obj of T,
                    <code>p->a()</code> invokes T::a()</li>
                <li> <b>Dynamic Binding. a() is overriden.</b></li>
                <li> Not insterested in whether <code>p</code> instantiate S or T. </li>
                <li> <b>A pointer variable p that points to a class object that has at least one virtual function is said
                    to be polymorphic.</b></li>
                <li> Pointer of generic(base) class & instantiation of specific(derived) obj.</li>
            </ul>
        <li>Dynamic Casting
            <div><code>Person* pp[10];</code>
                <br><code>pp[0] = new Person(...);</code>
                <br><code>pp[1] = new Student(...);</code>
                <br><code>pp[1]−>changeMajor("English");</code>
            </div>
            <ul>
                <li> pp[1] is a pointer of Person while changeMajor is a function of Student &#8594; ERROR!</li>
            </ul>
            <div><code>Student* sp = dynamic cast&#60;Student*&#62;(pp[1]);</code>
                <br><code>sp−>changeMajor("Chemistry");</code>
            </div>
            <ul>
                <li><b><code>dynamic_cast &#60;desired type&#62;</code></b></li>
                <li> for polymorphic obj( = has at least one virtual function), Dynamic Casting available.</li>
                <li> Dynamic casting is often applied for casting pointers within the class hierarchy.</li>
                <li> If an illegal pointer cast is attempted, then the result is a null pointer.</li>
                <div><code>for (int i = 0; i &#60; 100; i++){</code>
                    <br><code>Student *sp = dynamic cast&#60;Student*&#62;(pp[i]);</code>
                    <b><br><code>if (sp != NULL)</code></b>
                    <br><code>sp−>changeMajor("Undecided");</code>
                    <br><code>}</code>
                </div>
            </ul>
        </li>
        </li>
        <li>Interface vs Abstract Class
            <ol>
                <li>Interface(API, Application Programming Interface)</li>
                <li>Abstract Class
                    <ul>
                        <li>Pure Virtual Function</li>
                    </ul>
                </li>
                <li>Abstract Base Class: a base class in which all the functions are pure virtual</li>
            </ol>
        </li>
        </li>
    </ol>
    <h3>Templates</h3>
    <ol>
        <li>Function Template</li>
        <li>Class Template</li>
    </ol>
    <h3>Exceptions</h3>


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