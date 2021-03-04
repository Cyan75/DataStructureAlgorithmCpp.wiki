<html>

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
                <li><b> initialiser list </b>
                    <br><code> Person::Person(const string& nm, const string& id): name(nm), idNum(id){ }</code>
                    <br>
                </li>
                <li><b><u> initialise the base class constructor</u>, and the derived class constructor</b>
                    <br><code>Student::Student(const string& nm, const string& id, const string& maj, int year) : <u>Person(nm, id)</u>, major(maj), gradYear(year) { }</code>
                </li>
                <li>constructor initialisation
                    <ul>
                        <li>
                            <pre><code>class ClassA
{
    ClassA(int& val)<b>:m_val(val)</b>
    {
        // instead of m_val = val;
    }
}
                        </code></pre>
                        </li>
                    </ul>
                </li>
            </ul>
        </li>
        <li>Dynamic Instantiation? the base class distructor is automatically called
            <pre><code>Student* s = new Student("Carol", "34-927", "Physics", 2014);
delete s;</code></pre>
            <ul>
                <li>calls <code>~Student()</code> and then, calls <code>~Person()</code></li>
            </ul>
        </li>
        <li>Static Binding: scope follows obj's <u>declared</u> type
            <pre><code>Person* pp[10];
pp[0] = new Person(...);
pp[1] = new Student(...);</code></pre>
            <ul>
                <li>both <code>pp[0]->someMethod(...)</code> and <code>pp[1]->someMethod(...)</code> call
                    <code>Person::someMethod(...)</code>
                </li>
            </ul>
        </li>
        <li>Dynamic Binding: use of <b>virtual functions</b>
            <pre><code>Person* pp[10];
pp[0] = new Person(...);
pp[1] = new Student(...);</code></pre>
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
                    <code>p->a()</code> invokes T::a()
                </li>
                <li> <b>Dynamic Binding. a() is overriden.</b></li>
                <li> Not insterested in whether <code>p</code> instantiate S or T. </li>
                <li> <b>A pointer variable p that points to a class object that has at least one virtual function is
                        said
                        to be polymorphic.</b></li>
                <li> Pointer of generic(base) class & instantiation of specific(derived) obj.</li>
            </ul>
        <li>Dynamic Casting
            <pre><code>Person* pp[10];
pp[0] = new Person(...);
pp[1] = new Student(...);
pp[1]−>changeMajor("English");</code></pre>
            <ul>
                <li> pp[1] is a pointer of Person while changeMajor is a function of Student &#8594; ERROR!</li>
            </ul>
            <pre><code>Student* sp = dynamic_cast&#60;Student*&#62;(pp[1]);
                sp−>changeMajor("Chemistry");</code></pre>
            <ul>
                <li><b><code>dynamic_cast &#60;desired type&#62;</code></b></li>
                <li> for polymorphic obj( = has at least one virtual function), Dynamic Casting available.</li>
                <li> Dynamic casting is often applied for casting pointers within the class hierarchy.</li>
                <li> If an illegal pointer cast is attempted, then the result is a null pointer.</li>
                <pre><code>for (int i = 0; i &#60; 100; i++){
Student *sp = dynamic_cast&#60;Student*&#62;(pp[i]);
<b>if (sp != NULL)</b>
sp−>changeMajor("Undecided");
}</code></pre>
            </ul>
        </li>
        </li>
        <li>Interface vs Abstract Class
            <ol>
                <li>Interface(API, Application Programming Interface)</li>
                <li>Abstract Class: <b>a Base Class containing any pure virtual function</b>
                    <ul>
                        <li>provides information about a class' public member functions and how they are called. </li>
                        <li>Cannot be instantiated.</li>
                        <li>Pure Virtual Function
                            <ul>
                                <li><code>virtual int foo()<b> = 0</b></code></li>
                                <li>
                                    <pre><code>class A 
{ 
    public: <b>virtual</b> void fn() { } 
};
                                    
class B : public <b>virtual</b> A 
{
    public:
    virtual void fn() { }
};
</code></pre>
                                </li>
                                <li>vs (unpure) virtual function <code>virtual void uVF()</code>
                                    <ul>
                                        <li> its definition is given in the base class</li>
                                        <li> the base class can be instantiated</li>
                                    </ul>
                                </li>
                                <li>All derived class must redefine the pure virtual function. Otherwise, the derived
                                    class also becomes abstract</li>
                            </ul>
                        </li>
                    </ul>
                </li>
                <li>Interface: a base class in which all the functions are pure virtual</li>
            </ol>
        </li>
        </li>
    </ol>
    <h3>2-3. Templates</h3>
    <ol>
        <li>Function Template
            <table>
                <tr>
                    <th>Specialised Function</th>
                    <th>Generic Function</th>
                </tr>
                <tr>
                    <td>
                        <pre><code>int integerMin(int a, int b)
{ 
    return (a < b ? a : b); 
}</code></pre>
                    </td>
                    <td>

                        <pre><code>template &lt;typename T&gt;
T genericMin(T a, T b) 
{ 
    return (a < b ? a : b); 
}</code></pre>
                    </td>
                </tr>
            </table>
        </li>
        <li>Class Template
            <ul>
                <li>First Define a member function
                    <pre><code>template &lt;typename T&gt;
class BasicVector 
{ 
    public:
    BasicVector(int capac = 10);
    T& operator[ ](int i) ////overload operator []
    { return a[i]; }
    private:
    T* a; ///// array
    int capacity; ////// length of the array
};</code></pre>
                </li>
                <li>Then, define another member function out of the class(e.g.constructor)
                    <pre><code>template &lt;typename T&gt; // constructor
BasicVector&lt;T&gt;::BasicVector(int capac) 
{ capacity = capac;
    a = new T[capacity]; // allocate array storage
}</code></pre>
                </li>
                <li>Instantiation is done by assigning actual type in the angled brackets
                    <pre><code>BasicVector&lt;int&gt; iv(5); // vector of 5 integers
BasicVector&lt;double&gt; dv(20); // vector of 20 doubles
BasicVector&lt;string&gt; sv(10); // vector of 10 strings
</code></pre>
                </li>
            </ul>
        </li>
        <li>Templated Arguments</li>
    </ol>
    <h3>2-4. Exceptions</h3>
    <ul>
        <li>specify a function's exception: we don't need to catch exceptions in the function
            <br><code>void calculator() <b>throw(except1, except2)</b> {. . .}</code>
        </li>
        <li>w/o throw: throw any exception
            <br>
            <pre><code>void func1(); // can throw any exception
            void func2() throw(); // can throw no exceptions/code></pre>
        </li>
        <li>generic excetion class: using this as the base class, for any exception e, we can output e's error message
            by invoking the inherited getMessage function.</li>
    </ul>
    <h3> ADDITIONAL NOTES</h3>

<ul>
<li>Different meaning of Class, Object, and Instantiation in C++ and java
<ul><li>In object-oriented programming, some writers say that you instantiate a class to create an object, a concrete instance of the class. The object is an executable file that you can run on a computer.
</li>
<li>In the object-oriented programming language, Java, the object that you instantiate from a class is, confusingly enough, called a class instead of an object. In other words, using Java, you instantiate a class to create a specific class that is also an executable file you can run on a computer.
</li>
</ul></li></ul>

</body>

</html>