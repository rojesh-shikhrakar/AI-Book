# Additional Prolog Mini-Projects

## 1. University Course Registration Advisor

### 1.1 Problem

Build a system that recommends which courses a student may register for based on:

* Completed courses
* Prerequisites
* Co-requisites
* Credit limits
* Semester availability
* Programme requirements
* Schedule conflicts
* Minimum grades

This is a natural rule-based reasoning problem.

---

### 1.2 Knowledge Base

```prolog
:- module(course_advisor, [
    eligible/2,
    recommended_courses/2
]).

:- use_module(library(clpfd)).

course(programming_1, 3).
course(programming_2, 3).
course(database_systems, 3).
course(artificial_intelligence, 3).
course(machine_learning, 3).
course(final_project, 6).

prerequisite(programming_2, programming_1).
prerequisite(artificial_intelligence, programming_2).
prerequisite(machine_learning, artificial_intelligence).
prerequisite(final_project, database_systems).
prerequisite(final_project, machine_learning).

offered(programming_1, fall).
offered(programming_2, spring).
offered(database_systems, fall).
offered(artificial_intelligence, fall).
offered(machine_learning, spring).
offered(final_project, spring).

completed(sita, programming_1, 78).
completed(sita, programming_2, 72).
completed(sita, database_systems, 69).

minimum_passing_grade(50).
```

---

### 1.3 Prerequisite Checking

```prolog
passed(Student, Course) :-
    completed(Student, Course, Grade),
    minimum_passing_grade(Minimum),
    Grade >= Minimum.

all_prerequisites_met(Student, Course) :-
    forall(
        prerequisite(Course, RequiredCourse),
        passed(Student, RequiredCourse)
    ).
```

A course without prerequisites is automatically eligible under this rule because the `forall/2` goal has no counterexample.

---

### 1.4 Eligibility Rule

```prolog
eligible(Student, Course) :-
    course(Course, _),
    \+ passed(Student, Course),
    all_prerequisites_met(Student, Course).
```

Semester-specific eligibility:

```prolog
eligible(Student, Course, Semester) :-
    eligible(Student, Course),
    offered(Course, Semester).
```

---

### 1.5 Recommendation Query

```prolog
recommended_courses(Student, Courses) :-
    findall(
        Course,
        eligible(Student, Course),
        Courses
    ).
```

Example:

```prolog
?- recommended_courses(sita, Courses).
Courses = [artificial_intelligence].
```

---

### 1.6 Adding Explanations

```prolog
eligibility_explanation(Student, Course, eligible) :-
    eligible(Student, Course).

eligibility_explanation(Student, Course,
                        missing_prerequisite(RequiredCourse)) :-
    prerequisite(Course, RequiredCourse),
    \+ passed(Student, RequiredCourse).
```

Example:

```prolog
?- eligibility_explanation(sita, machine_learning, Explanation).
Explanation = missing_prerequisite(artificial_intelligence).
```

---

### 1.7 Why Prolog Is Well Suited

The problem consists mainly of relationships:

```text
Course A requires Course B.
Student X completed Course B.
Course A is offered in semester Y.
```

Prolog directly represents these relationships as facts and rules.

Adding a new academic policy often requires adding one rule rather than rewriting a control-flow algorithm.

For example:

```prolog
eligible(Student, internship) :-
    total_completed_credits(Student, Credits),
    Credits >= 90,
    passed(Student, professional_practice).
```

This closely resembles the policy statement itself.

---

### 1.8 Comparison with Other Languages

In Python or Java, this system would commonly require:

* Course classes
* Student classes
* Loops over prerequisites
* Conditional branches
* Explicit failure handling
* Recursive dependency traversal
* Explanation-generation code

A Python implementation might look like:

```python
def eligible(student, course):
    if course in student.completed_courses:
        return False

    for prerequisite in course.prerequisites:
        if prerequisite not in student.completed_courses:
            return False

    return True
```

This works, but it encodes one execution direction.

The Prolog rule:

```prolog
eligible(Student, Course)
```

can answer several questions:

```prolog
?- eligible(sita, Course).
```

```prolog
?- eligible(Student, artificial_intelligence).
```

```prolog
?- eligible(Student, Course).
```

Prolog is therefore better when the same knowledge must support many forms of inquiry.

---

# 2. Medical Triage Rule System

## 2.1 Problem

Create a simple educational triage system that classifies cases into:

* Emergency
* Urgent
* Routine
* Self-care

The system is not a replacement for a medical professional. Its purpose is to demonstrate rule-based reasoning.

---

## 2.2 Symptoms and Patient Data

```prolog
symptom(patient_1, chest_pain).
symptom(patient_1, shortness_of_breath).
symptom(patient_1, sweating).

symptom(patient_2, fever).
symptom(patient_2, sore_throat).

symptom(patient_3, mild_headache).

age(patient_1, 61).
age(patient_2, 24).
age(patient_3, 19).
```

---

## 2.3 Triage Rules

```prolog
emergency_case(Patient) :-
    symptom(Patient, chest_pain),
    symptom(Patient, shortness_of_breath).

emergency_case(Patient) :-
    symptom(Patient, unconsciousness).

emergency_case(Patient) :-
    symptom(Patient, severe_bleeding).

urgent_case(Patient) :-
    symptom(Patient, high_fever),
    symptom(Patient, confusion).

urgent_case(Patient) :-
    symptom(Patient, persistent_vomiting).

routine_case(Patient) :-
    symptom(Patient, fever),
    symptom(Patient, sore_throat).

self_care_case(Patient) :-
    symptom(Patient, mild_headache),
    \+ symptom(Patient, neurological_symptom).
```

---

## 2.4 Priority Classification

Rules should be evaluated by severity.

```prolog
triage(Patient, emergency) :-
    emergency_case(Patient),
    !.

triage(Patient, urgent) :-
    urgent_case(Patient),
    !.

triage(Patient, routine) :-
    routine_case(Patient),
    !.

triage(Patient, self_care) :-
    self_care_case(Patient).
```

Example:

```prolog
?- triage(patient_1, Priority).
Priority = emergency.
```

---

## 2.5 Explanation Generation

```prolog
triage_explanation(Patient, emergency,
                   evidence([chest_pain, shortness_of_breath])) :-
    symptom(Patient, chest_pain),
    symptom(Patient, shortness_of_breath).

triage_explanation(Patient, routine,
                   evidence([fever, sore_throat])) :-
    symptom(Patient, fever),
    symptom(Patient, sore_throat).
```

Query:

```prolog
?- triage_explanation(patient_1, Priority, Evidence).
Priority = emergency,
Evidence = evidence([chest_pain, shortness_of_breath]).
```

---

## 2.6 Why Prolog Is Well Suited

Triage systems are primarily collections of conditional rules:

```text
If chest pain and shortness of breath are present,
classify the case as an emergency.
```

This maps directly to:

```prolog
emergency_case(Patient) :-
    symptom(Patient, chest_pain),
    symptom(Patient, shortness_of_breath).
```

The rules are:

* Human-readable
* Independently testable
* Easy to extend
* Easy to inspect
* Suitable for explanation generation

---

## 2.7 Comparison with Other Languages

In conventional languages, rules often become deeply nested conditional structures:

```python
if chest_pain:
    if shortness_of_breath:
        classification = "emergency"
    elif fever:
        classification = "urgent"
```

As the number of symptoms grows, conditional branches become difficult to manage.

A rule engine can also be built in Java or Python, but then the programmer is effectively recreating capabilities that Prolog already provides:

* Pattern matching
* Rule selection
* Search
* Backtracking
* Logical inference

Prolog is particularly advantageous when domain experts need to inspect or review the reasoning rules.

---

# 3. Employee Shift Scheduling System

## 3.1 Problem

Assign employees to shifts while satisfying constraints such as:

* Each shift must have enough staff.
* Employees cannot work overlapping shifts.
* Employees have availability restrictions.
* Certain shifts require specific skills.
* Maximum weekly work hours must not be exceeded.
* Night shifts must be distributed fairly.

This is a classic Constraint Satisfaction Problem.

---

## 3.2 Basic Model

Suppose there are three employees and three shifts.

```prolog
:- use_module(library(clpfd)).

employee(alice, [customer_service]).
employee(bob, [customer_service, supervisor]).
employee(carol, [technical_support]).

shift(morning, customer_service).
shift(evening, technical_support).
shift(night, supervisor).
```

Represent each shift assignment using an employee number:

```text
1 = Alice
2 = Bob
3 = Carol
```

---

## 3.3 Constraint Model

```prolog
schedule([Morning, Evening, Night]) :-
    Assignments = [Morning, Evening, Night],
    Assignments ins 1..3,

    all_distinct(Assignments),

    qualified_for_shift(Morning, morning),
    qualified_for_shift(Evening, evening),
    qualified_for_shift(Night, night),

    labeling([ff], Assignments).
```

Qualification rules:

```prolog
qualified_for_shift(1, morning).
qualified_for_shift(2, morning).

qualified_for_shift(3, evening).

qualified_for_shift(2, night).
```

Query:

```prolog
?- schedule(Schedule).
Schedule = [1, 3, 2].
```

Meaning:

* Alice works morning.
* Carol works evening.
* Bob works night.

---

## 3.4 Extended Weekly Scheduling

A larger version could represent:

```prolog
weekly_schedule([
    monday(M1, E1, N1),
    tuesday(M2, E2, N2),
    wednesday(M3, E3, N3)
]).
```

Constraints may include:

```prolog
maximum_night_shifts(Employee, Assignments, Maximum).
minimum_rest_between_shifts(Employee, Assignments).
required_skill(Shift, Skill).
employee_has_skill(Employee, Skill).
```

---

## 3.5 Optimization

Suppose each assignment has a preference penalty.

```prolog
preference_penalty(alice, morning, 0).
preference_penalty(alice, night, 5).
preference_penalty(bob, morning, 2).
preference_penalty(bob, night, 0).
```

The objective becomes:

```prolog
labeling([min(TotalPenalty)], Variables).
```

The solver searches for a schedule that is valid and minimizes dissatisfaction.

---

## 3.6 Why Prolog Is Well Suited

Scheduling is not mainly a sequence of operations. It is a set of restrictions that must hold simultaneously.

Prolog constraint libraries allow the developer to state:

```prolog
Employee in 1..10,
all_distinct(Assignments),
TotalHours #=< 40,
NightShifts #=< 2.
```

The solver determines how to satisfy those conditions.

This separates:

* The problem definition
* The search algorithm

The programmer describes a valid schedule instead of manually implementing the search process.

---

## 3.7 Comparison with Other Languages

In Python, Java, or C++, the programmer may need to:

* Generate assignment combinations
* Check every constraint
* Backtrack manually
* Track partial assignments
* Implement pruning
* Optimize the objective

A brute-force structure might be:

```python
for morning in employees:
    for evening in employees:
        for night in employees:
            if valid(morning, evening, night):
                solutions.append(...)
```

This becomes impractical as the number of workers and shifts increases.

Python can use libraries such as OR-Tools, and Java can use constraint-solving frameworks. In those cases, the comparison is not between Prolog and raw Python syntax, but between two constraint-programming environments.

Prolog remains attractive when scheduling must also integrate with:

* Business rules
* Recursive eligibility
* Explanation generation
* Symbolic knowledge

---

# 4. Cybersecurity Access-Control Engine

## 4.1 Problem

Determine whether a user is permitted to perform an action on a resource.

The system may include:

* Users
* Roles
* Permissions
* Role inheritance
* Resource ownership
* Department membership
* Explicit denial rules
* Temporary access
* Contextual restrictions

---

## 4.2 Basic Facts

```prolog
user(alice).
user(bob).
user(carol).

role(alice, developer).
role(bob, manager).
role(carol, intern).

role_inherits(manager, developer).
role_inherits(administrator, manager).

permission(developer, read, source_code).
permission(manager, approve, deployment).
permission(administrator, delete, user_account).

owner(alice, project_alpha).
```

---

## 4.3 Recursive Role Inheritance

```prolog
:- table inherited_role/2.

inherited_role(Role, Role).

inherited_role(Role, ParentRole) :-
    role_inherits(Role, ImmediateParent),
    inherited_role(ImmediateParent, ParentRole).
```

A manager inherits developer permissions:

```prolog
has_permission(User, Action, Resource) :-
    role(User, Role),
    inherited_role(Role, PermissionRole),
    permission(PermissionRole, Action, Resource).
```

---

## 4.4 Ownership Rule

```prolog
has_permission(User, edit, Resource) :-
    owner(User, Resource).
```

---

## 4.5 Explicit Denial

```prolog
denied(carol, read, confidential_report).
```

Final authorization rule:

```prolog
allowed(User, Action, Resource) :-
    has_permission(User, Action, Resource),
    \+ denied(User, Action, Resource).
```

---

## 4.6 Query Examples

```prolog
?- allowed(bob, read, source_code).
true.
```

Bob is a manager, and managers inherit developer permissions.

```prolog
?- allowed(alice, edit, project_alpha).
true.
```

Alice owns the resource.

---

## 4.7 Explanation

```prolog
access_explanation(User, Action, Resource,
                   inherited_permission(Role, PermissionRole)) :-
    role(User, Role),
    inherited_role(Role, PermissionRole),
    permission(PermissionRole, Action, Resource),
    \+ denied(User, Action, Resource).

access_explanation(User, edit, Resource,
                   resource_owner) :-
    owner(User, Resource).
```

---

## 4.8 Why Prolog Is Well Suited

Authorization systems are fundamentally deductive:

```text
Bob is a manager.
A manager inherits developer privileges.
Developers may read source code.
Therefore, Bob may read source code.
```

Prolog performs this inference naturally.

Recursive relationships such as role inheritance are especially concise:

```prolog
inherited_role(Role, ParentRole)
```

Tabling makes the relation efficient and prevents nontermination when role graphs contain cycles.

---

## 4.9 Comparison with Other Languages

In Java, access control may be implemented through:

* Multiple classes
* Role objects
* Permission sets
* Recursive traversal
* Caches
* Conflict resolution
* Explicit explanation logic

Conventional languages are often better for integrating with application infrastructure, but Prolog is better for expressing the actual policy logic.

A practical architecture may use:

```text
Main application: Java, Python, Go, or TypeScript
Authorization reasoning: Prolog
Database: PostgreSQL
API: REST or message queue
```

Prolog becomes the policy decision engine.

---

# 5. Travel Route Planner

## 5.1 Problem

Find travel routes between cities based on:

* Direct connections
* Travel time
* Cost
* Transport type
* Maximum number of transfers
* Restricted routes
* Preferred transport modes

---

## 5.2 Route Facts

```prolog
connection(kathmandu, pokhara, bus, 7, 15).
connection(kathmandu, bharatpur, bus, 5, 10).
connection(bharatpur, pokhara, bus, 4, 8).
connection(kathmandu, pokhara, flight, 1, 120).
connection(pokhara, jomsom, flight, 1, 90).
connection(pokhara, jomsom, jeep, 9, 25).
```

Arguments:

```text
Origin, Destination, Mode, Hours, Cost
```

---

## 5.3 Direct and Indirect Routes

```prolog
route(From, To, [leg(From, To, Mode, Hours, Cost)],
      Hours, Cost) :-
    connection(From, To, Mode, Hours, Cost).

route(From, To,
      [leg(From, Next, Mode, Hours, Cost)|RemainingRoute],
      TotalHours,
      TotalCost) :-
    connection(From, Next, Mode, Hours, Cost),
    route(Next, To, RemainingRoute, RemainingHours, RemainingCost),
    TotalHours is Hours + RemainingHours,
    TotalCost is Cost + RemainingCost.
```

This version needs cycle protection.

---

## 5.4 Cycle-Safe Route Search

```prolog
route(From, To, Route, Hours, Cost) :-
    route(From, To, [From], Route, Hours, Cost).

route(From, To, _Visited,
      [leg(From, To, Mode, Hours, Cost)],
      Hours,
      Cost) :-
    connection(From, To, Mode, Hours, Cost).

route(From, To, Visited,
      [leg(From, Next, Mode, Hours, Cost)|Route],
      TotalHours,
      TotalCost) :-
    connection(From, Next, Mode, Hours, Cost),
    \+ memberchk(Next, Visited),
    route(
        Next,
        To,
        [Next|Visited],
        Route,
        RemainingHours,
        RemainingCost
    ),
    TotalHours is Hours + RemainingHours,
    TotalCost is Cost + RemainingCost.
```

---

## 5.5 Cheapest Route

```prolog
cheapest_route(From, To, BestRoute, LowestCost) :-
    findall(
        Cost-Route,
        route(From, To, Route, _Hours, Cost),
        Routes
    ),
    sort(Routes, [LowestCost-BestRoute|_]).
```

Query:

```prolog
?- cheapest_route(kathmandu, jomsom, Route, Cost).
```

---

## 5.6 Route Restrictions

Avoid flights:

```prolog
no_flight_route(From, To, Route, Hours, Cost) :-
    route(From, To, Route, Hours, Cost),
    \+ member(leg(_, _, flight, _, _), Route).
```

Maximum budget:

```prolog
route_within_budget(From, To, Budget, Route) :-
    route(From, To, Route, _Hours, Cost),
    Cost =< Budget.
```

---

## 5.7 Why Prolog Is Well Suited

Route planning involves:

* Recursive graph traversal
* Multiple possible paths
* Backtracking
* Constraints
* Optimization

Prolog naturally generates alternative paths.

The same route relation can support:

```prolog
?- route(kathmandu, Destination, Route, Hours, Cost).
```

```prolog
?- route(Origin, pokhara, Route, Hours, Cost).
```

```prolog
?- route(kathmandu, pokhara, Route, Hours, Cost).
```

This is more flexible than a function designed only as:

```python
find_route(origin, destination)
```

---

## 5.8 Comparison with Other Languages

Python, Java, and C++ offer excellent graph libraries and may outperform Prolog for very large weighted networks.

However, Prolog becomes especially useful when routing is combined with symbolic conditions:

```text
Avoid border crossings.
Use only accessible transport.
Do not travel through restricted regions.
Require accommodation at overnight stops.
Prefer environmentally friendly routes.
```

These conditions can be expressed as independent logical rules rather than embedded inside a complex graph algorithm.

---

# 6. Product Configuration System

## 6.1 Problem

Configure a computer or industrial product based on compatibility rules.

For a computer:

* CPU must match the motherboard socket.
* Motherboard must support the selected RAM type.
* Power supply must meet power requirements.
* Case must support the motherboard size.
* Budget must not be exceeded.
* Some components cannot be combined.

---

## 6.2 Component Facts

```prolog
cpu(ryzen_5, am5, 180, 65).
cpu(ryzen_9, am5, 450, 170).
cpu(core_i5, lga1700, 220, 125).

motherboard(b650, am5, ddr5, atx, 160).
motherboard(z790, lga1700, ddr5, atx, 250).

ram(corsair_32gb, ddr5, 100).
ram(kingston_16gb, ddr5, 60).

power_supply(psu_500w, 500, 70).
power_supply(psu_750w, 750, 120).

case(mid_tower, atx, 80).
case(compact_case, matx, 60).
```

---

## 6.3 Valid Configuration

```prolog
valid_configuration(
    configuration(CPU, Motherboard, RAM, PSU, Case),
    TotalCost
) :-
    cpu(CPU, Socket, CPUCost, CPUPower),
    motherboard(
        Motherboard,
        Socket,
        RAMType,
        FormFactor,
        MotherboardCost
    ),
    ram(RAM, RAMType, RAMCost),
    power_supply(PSU, Wattage, PSUCost),
    case(Case, FormFactor, CaseCost),

    required_power(CPUPower, RequiredWattage),
    Wattage >= RequiredWattage,

    TotalCost is CPUCost
              + MotherboardCost
              + RAMCost
              + PSUCost
              + CaseCost.
```

Power estimate:

```prolog
required_power(CPUPower, RequiredWattage) :-
    RequiredWattage is CPUPower + 250.
```

---

## 6.4 Budget-Constrained Configuration

```prolog
configuration_within_budget(Budget, Configuration, Cost) :-
    valid_configuration(Configuration, Cost),
    Cost =< Budget.
```

Query:

```prolog
?- configuration_within_budget(600, Configuration, Cost).
```

Prolog generates every compatible configuration under the budget.

---

## 6.5 Recommendation Rules

```prolog
recommended_for(gaming,
                configuration(CPU, Motherboard, RAM, PSU, Case)) :-
    valid_configuration(
        configuration(CPU, Motherboard, RAM, PSU, Case),
        _
    ),
    member(CPU, [ryzen_9, core_i5]).
```

---

## 6.6 Why Prolog Is Well Suited

Configuration problems involve many compatibility relationships:

```text
This CPU requires socket AM5.
This motherboard supports socket AM5.
This motherboard supports DDR5.
This RAM uses DDR5.
```

Unification performs much of the compatibility checking automatically.

In:

```prolog
cpu(CPU, Socket, _, _),
motherboard(Motherboard, Socket, RAMType, _, _)
```

both components must share the same `Socket` value.

There is no separate imperative check such as:

```python
if cpu.socket == motherboard.socket:
```

Unification itself enforces compatibility.

---

## 6.7 Comparison with Other Languages

An object-oriented implementation would typically require:

* Component classes
* Compatibility methods
* Validation methods
* Nested loops
* Exception handling
* Configuration builders

Prolog is better when the primary requirement is to enumerate all valid configurations and explain why others are invalid.

Conventional languages may be better for:

* User-interface development
* Payment processing
* Inventory management
* Large-scale commerce infrastructure

A hybrid system can use Prolog as the configuration engine.

---

# 7. Legal or Regulatory Compliance Checker

## 7.1 Problem

Determine whether an organization or transaction satisfies a collection of rules.

Example areas:

* Procurement eligibility
* Data-protection compliance
* Licensing
* Tax classification
* Employee-policy compliance
* Grant eligibility

---

## 7.2 Organization Facts

```prolog
registered(company_a).
tax_clearance(company_a).
audited(company_a).
years_operating(company_a, 5).
annual_revenue(company_a, 250000).

registered(company_b).
years_operating(company_b, 1).
annual_revenue(company_b, 50000).
```

---

## 7.3 Eligibility Rules

```prolog
eligible_for_contract(Company) :-
    registered(Company),
    tax_clearance(Company),
    audited(Company),
    years_operating(Company, Years),
    Years >= 3.
```

---

## 7.4 Reasons for Ineligibility

```prolog
missing_requirement(Company, registration) :-
    \+ registered(Company).

missing_requirement(Company, tax_clearance) :-
    \+ tax_clearance(Company).

missing_requirement(Company, audit_report) :-
    \+ audited(Company).

missing_requirement(Company, operating_history) :-
    years_operating(Company, Years),
    Years < 3.
```

Collect all missing requirements:

```prolog
compliance_report(Company, Report) :-
    findall(
        Requirement,
        missing_requirement(Company, Requirement),
        Missing
    ),
    (
        Missing = []
    ->
        Report = compliant
    ;
        Report = non_compliant(Missing)
    ).
```

Query:

```prolog
?- compliance_report(company_b, Report).
Report = non_compliant(
    [tax_clearance, audit_report, operating_history]
).
```

---

## 7.5 Rule Versioning

Policies change over time.

```prolog
contract_rule(2025, minimum_years, 3).
contract_rule(2026, minimum_years, 2).
```

Version-aware rule:

```prolog
eligible_for_contract(Company, Year) :-
    registered(Company),
    tax_clearance(Company),
    audited(Company),
    contract_rule(Year, minimum_years, MinimumYears),
    years_operating(Company, Years),
    Years >= MinimumYears.
```

---

## 7.6 Why Prolog Is Well Suited

Legal and regulatory policies are typically written as conditional statements:

```text
An applicant is eligible if it is registered,
has valid tax clearance,
has an audit report,
and has operated for at least three years.
```

This can be translated almost directly into a Prolog rule.

The system can also answer:

* Who is compliant?
* Which rules failed?
* Which rule version applied?
* What evidence supports the conclusion?
* What change would make the applicant eligible?

---

## 7.7 Comparison with Other Languages

In traditional application code, policies often become scattered across:

* Controllers
* Services
* Database queries
* Validation classes
* User-interface logic

This creates maintenance and auditability problems.

Prolog allows policy logic to be centralized as an executable rule base.

This does not mean Prolog automatically resolves legal ambiguity. Legal interpretation still requires domain expertise. Prolog is useful once the policy has been formalized.

---

# 8. Natural-Language Command Interpreter

## 8.1 Problem

Parse simple commands such as:

```text
move the robot to room three
pick up the red box
open the main door
```

Convert them into structured commands:

```prolog
move(robot, room(3))
pick_up(box(red))
open(door(main))
```

---

## 8.2 Grammar

```prolog
command(move(robot, Room)) -->
    [move, the, robot, to],
    room(Room).

command(pick_up(box(Color))) -->
    [pick, up, the],
    color(Color),
    [box].

command(open(door(Name))) -->
    [open, the],
    door_name(Name),
    [door].

room(room(1)) --> [room, one].
room(room(2)) --> [room, two].
room(room(3)) --> [room, three].

color(red) --> [red].
color(blue) --> [blue].
color(green) --> [green].

door_name(main) --> [main].
door_name(side) --> [side].
```

---

## 8.3 Parsing

```prolog
?- phrase(
       command(Command),
       [move, the, robot, to, room, three]
   ).

Command = move(robot, room(3)).
```

---

## 8.4 Generating Language

The same grammar can generate valid commands:

```prolog
?- phrase(command(move(robot, room(2))), Words).
Words = [move, the, robot, to, room, two].
```

---

## 8.5 Adding Semantics

Suppose the robot cannot enter a locked room.

```prolog
locked(room(3)).

valid_command(move(robot, Room)) :-
    \+ locked(Room).

valid_command(pick_up(box(_))).
valid_command(open(door(_))).
```

Combined parser and validator:

```prolog
understand(Words, Command) :-
    phrase(command(Command), Words),
    valid_command(Command).
```

---

## 8.6 Why Prolog Is Well Suited

DCGs are native grammar notation.

A grammar rule:

```prolog
command(move(robot, Room)) -->
    [move, the, robot, to],
    room(Room).
```

simultaneously describes:

* The valid word sequence
* The resulting semantic structure
* A possible generation pattern

This is more declarative than manually consuming tokens.

---

## 8.7 Comparison with Other Languages

A Python parser might require:

* Token indexes
* Conditional checks
* Regular expressions
* Parser state
* Error recovery
* Syntax-tree construction

Parser-generator libraries can reduce this burden, but Prolog DCGs integrate parsing directly with logical rules.

Prolog is especially suitable when parsing must immediately connect to:

* Domain knowledge
* Constraints
* Rule-based interpretation
* Ambiguity resolution
* Semantic reasoning

---

# 9. Academic Timetable Generator

## 9.1 Problem

Assign classes to rooms and time slots while satisfying:

* Teachers cannot teach two classes simultaneously.
* Students cannot attend overlapping classes.
* Room capacity must be sufficient.
* Laboratory courses require laboratory rooms.
* Certain teachers are unavailable during certain slots.
* Some courses should be scheduled before others.

---

## 9.2 Basic Data

```prolog
course(ai, teacher_1, 40, lecture).
course(database, teacher_2, 35, lecture).
course(network_lab, teacher_1, 25, laboratory).

room(room_101, 50, lecture).
room(room_102, 40, lecture).
room(lab_1, 30, laboratory).

time_slot(1).
time_slot(2).
time_slot(3).
```

---

## 9.3 Room Compatibility

```prolog
suitable_room(Course, Room) :-
    course(Course, _, Students, Type),
    room(Room, Capacity, Type),
    Capacity >= Students.
```

---

## 9.4 Timetable Representation

```prolog
assignment(Course, Room, Slot)
```

A possible timetable:

```prolog
[
    assignment(ai, room_101, 1),
    assignment(database, room_102, 2),
    assignment(network_lab, lab_1, 3)
]
```

---

## 9.5 Conflict Rules

Teacher conflict:

```prolog
teacher_conflict(
    assignment(Course1, _, Slot),
    assignment(Course2, _, Slot)
) :-
    Course1 \= Course2,
    course(Course1, Teacher, _, _),
    course(Course2, Teacher, _, _).
```

Room conflict:

```prolog
room_conflict(
    assignment(Course1, Room, Slot),
    assignment(Course2, Room, Slot)
) :-
    Course1 \= Course2.
```

---

## 9.6 Why Prolog Is Well Suited

Timetabling combines:

* Symbolic compatibility
* Numeric constraints
* Search
* Optimization
* Conflict detection

Prolog can model symbolic conditions as rules and numeric conditions using CLP(FD).

For example:

```prolog
RoomCapacity #>= StudentCount
```

and:

```prolog
suitable_room(Course, Room)
```

can coexist naturally in one system.

---

## 9.7 Comparison with Other Languages

General-purpose languages can implement timetabling, but the programmer must usually create a search or optimization layer.

Prolog already provides:

* Backtracking
* Constraint propagation
* Symbolic rule evaluation
* Solution enumeration

For industrial-scale timetabling, dedicated optimization solvers may be faster. Prolog remains valuable for prototyping, explainability, and policy-heavy constraints.

---

# 10. Fault Diagnosis Expert System

## 10.1 Problem

Diagnose computer or network faults based on observed symptoms.

---

## 10.2 Symptoms

```prolog
observed(computer_1, no_power_light).
observed(computer_1, fan_not_running).

observed(computer_2, internet_unavailable).
observed(computer_2, router_connected).
observed(computer_2, websites_not_resolving).
```

---

## 10.3 Diagnosis Rules

```prolog
diagnosis(Device, power_supply_failure) :-
    observed(Device, no_power_light),
    observed(Device, fan_not_running).

diagnosis(Device, dns_failure) :-
    observed(Device, internet_unavailable),
    observed(Device, router_connected),
    observed(Device, websites_not_resolving).

diagnosis(Device, network_cable_failure) :-
    observed(Device, internet_unavailable),
    observed(Device, network_indicator_off).
```

---

## 10.4 Recommended Actions

```prolog
recommended_action(power_supply_failure,
                   inspect_power_cable).

recommended_action(power_supply_failure,
                   test_power_supply_unit).

recommended_action(dns_failure,
                   verify_dns_configuration).

recommended_action(dns_failure,
                   try_alternate_dns_server).
```

Combined query:

```prolog
troubleshoot(Device, Diagnosis, Action) :-
    diagnosis(Device, Diagnosis),
    recommended_action(Diagnosis, Action).
```

---

## 10.5 Why Prolog Is Well Suited

Diagnostic systems reason backward from a possible conclusion.

To prove:

```prolog
diagnosis(Device, dns_failure)
```

Prolog checks whether the required symptoms are present.

This resembles expert reasoning:

```text
A DNS failure is likely if the network is connected
but domain names cannot be resolved.
```

Prolog’s backward-chaining execution is particularly appropriate for this structure.

---

## 10.6 Comparison with Other Languages

In Python or Java, the system may require:

* A rule-engine framework
* Explicit condition evaluation
* Priority management
* Explanation tracking
* Repeated loops through rules

Prolog provides rule execution natively.

Prolog is not necessarily better for collecting sensor data or building the user interface. It is better for the inference layer that interprets the evidence.

---

# 11. Social Network Relationship Analyzer

## 11.1 Problem

Analyze relationships such as:

* Friends
* Mutual friends
* Colleagues
* Indirect connections
* Communities
* Recommendations
* Conflict-of-interest paths

---

## 11.2 Facts

```prolog
friend(alice, bob).
friend(bob, carol).
friend(carol, david).
friend(alice, erin).
friend(erin, david).
```

Make friendship symmetric:

```prolog
connected(X, Y) :-
    friend(X, Y).

connected(X, Y) :-
    friend(Y, X).
```

---

## 11.3 Mutual Friends

```prolog
mutual_friend(Person1, Person2, Mutual) :-
    connected(Person1, Mutual),
    connected(Person2, Mutual),
    dif(Person1, Person2).
```

---

## 11.4 Indirect Connection

```prolog
:- table reachable_person/2.

reachable_person(X, Y) :-
    connected(X, Y).

reachable_person(X, Y) :-
    connected(X, Z),
    reachable_person(Z, Y).
```

---

## 11.5 Friend Recommendation

```prolog
recommended_friend(Person, Candidate) :-
    mutual_friend(Person, Candidate, _),
    dif(Person, Candidate),
    \+ connected(Person, Candidate).
```

---

## 11.6 Why Prolog Is Well Suited

Social networks are graph structures with recursive relationships.

Questions such as:

```text
Who is connected to Alice?
Who shares a mutual friend with Bob?
Can Carol reach Erin through the network?
```

map directly to Prolog queries.

Tabling makes recursive graph reasoning concise and robust.

---

## 11.7 Comparison with Other Languages

Graph databases and graph-processing libraries may be better for extremely large networks.

However, Prolog is better when graph relationships must be combined with logical rules:

```prolog
conflict_of_interest(Person1, Person2) :-
    related(Person1, Person2).

conflict_of_interest(Person1, Person2) :-
    shared_company(Person1, Person2).

conflict_of_interest(Person1, Person2) :-
    financial_connection(Person1, Person2).
```

The advantage is not merely graph traversal, but graph traversal combined with symbolic reasoning.

---

# 12. Rule-Based Product Recommendation Engine

## 12.1 Problem

Recommend products based on:

* Budget
* Use case
* Portability
* Performance requirements
* User preferences
* Product characteristics
* Exclusion rules

---

## 12.2 Product Facts

```prolog
laptop(model_a, 700, light, medium, long_battery).
laptop(model_b, 1200, medium, high, medium_battery).
laptop(model_c, 1800, heavy, very_high, short_battery).
```

Arguments:

```text
Model, Price, WeightClass, Performance, Battery
```

---

## 12.3 Recommendation Rules

```prolog
recommended(Model, Preferences) :-
    Preferences = preferences{
        budget: Budget,
        use: Use,
        portable: Portable
    },

    laptop(Model, Price, Weight, Performance, _Battery),

    Price =< Budget,
    suitable_performance(Use, Performance),
    portability_requirement(Portable, Weight).
```

Performance mapping:

```prolog
suitable_performance(office, medium).
suitable_performance(office, high).
suitable_performance(office, very_high).

suitable_performance(development, high).
suitable_performance(development, very_high).

suitable_performance(machine_learning, very_high).
```

Portability:

```prolog
portability_requirement(true, light).
portability_requirement(false, _).
```

---

## 12.4 Explanation

```prolog
recommendation_reason(Model, Preferences,
                      reason(within_budget,
                             suitable_performance,
                             portable)) :-
    recommended(Model, Preferences),
    Preferences.portable == true.
```

---

## 12.5 Why Prolog Is Well Suited

Recommendation systems based on explicit rules require matching user constraints against product properties.

Prolog is suitable because:

* Rules are transparent.
* Multiple recommendations are generated naturally.
* Exclusion rules are easy to add.
* Explanations can be derived from the same rules.
* Queries can be reversed.

For example:

```prolog
?- recommended(Model, Preferences).
```

can discover products for known preferences.

The system can also ask:

```prolog
?- recommended(model_b, Preferences).
```

to investigate which preference profiles would make `model_b` appropriate.

---

## 12.6 Comparison with Other Languages

Machine-learning recommendation systems are better when recommendations depend on:

* Large interaction histories
* Collaborative filtering
* Embeddings
* Statistical prediction

Prolog is better when recommendations depend on:

* Explicit domain rules
* Hard constraints
* Regulatory restrictions
* Explainability
* Small or unavailable historical datasets

A hybrid system can use machine learning to rank candidates and Prolog to enforce hard business rules.

---

# 13. Comparison Summary

| Mini-project          | Key Prolog strength                     | Why conventional code becomes harder             |
| --------------------- | --------------------------------------- | ------------------------------------------------ |
| Course advisor        | Rule inference and dependency reasoning | Many prerequisite loops and branching conditions |
| Triage system         | Human-readable expert rules             | Large nested condition trees                     |
| Shift scheduler       | Constraint propagation and search       | Manual combinatorial search                      |
| Access control        | Recursive role inheritance              | Complex policy traversal and explanation logic   |
| Route planner         | Backtracking over graph paths           | Explicit path generation and state tracking      |
| Product configurator  | Unification and compatibility rules     | Numerous compatibility checks                    |
| Compliance checker    | Executable policies and explanations    | Rules scattered across services                  |
| Language parser       | Native DCG grammar notation             | Manual token and parser-state management         |
| Timetable generator   | Mixed symbolic and numeric constraints  | Custom search and conflict checking              |
| Fault diagnosis       | Backward chaining                       | Manual rule-engine implementation                |
| Social graph analyzer | Recursive graph relations               | Repeated traversal algorithms                    |
| Recommendation engine | Transparent rule-based filtering        | Conditional logic becomes fragmented             |

---

# 14. When Prolog Is Actually the Better Choice

Prolog is usually a strong choice when the problem has several of these characteristics:

## 14.1 The problem is rule-heavy

Examples:

* Eligibility
* Compliance
* Diagnosis
* Authorization
* Policy evaluation

The core logic can be written as declarative rules.

---

## 14.2 The problem contains recursive relationships

Examples:

* Ancestors
* Role inheritance
* Graph reachability
* Dependency chains
* Organizational hierarchy

Recursion is a natural part of Prolog’s execution model.

---

## 14.3 The system must find combinations

Examples:

* Scheduling
* Timetabling
* Resource allocation
* Product configuration
* Puzzle solving

Backtracking and constraints provide the search machinery.

---

## 14.4 The same knowledge must support multiple query directions

A conventional function usually has one direction:

```python
output = calculate(input)
```

A Prolog relation may support several modes:

```prolog
relationship(Input, Output).
```

It may be queried with:

* Known input
* Known output
* Partially known values
* Both values unknown

---

## 14.5 Explainability matters

Prolog rules can support structured explanations:

```prolog
decision(Person, approved,
         because([
             registered,
             tax_clearance_valid,
             minimum_experience_met
         ])).
```

This is valuable in:

* Healthcare
* Government
* Finance
* Education
* Legal systems
* Security systems

---

## 14.6 The problem combines symbolic and constraint reasoning

For example, a timetable may require both:

```prolog
teacher(Teacher, Course)
```

and:

```prolog
StartTime #< EndTime
```

Prolog can represent symbolic relationships and numeric constraints in the same program.

---

# 15. When Another Language May Be Better

Prolog should not be selected merely because a problem contains rules.

Other languages may be more appropriate for:

* High-performance numerical computing
* Deep learning training
* Graphics and game engines
* Mobile user interfaces
* Large-scale data transformation
* Device drivers
* Systems programming
* Conventional CRUD applications
* Data engineering pipelines

For these systems, Prolog can still serve as a specialized reasoning component.

---

# 16. Recommended Hybrid Architecture

A practical modern system may combine languages:

```text
┌─────────────────────────────────┐
│ Web or mobile frontend          │
│ TypeScript, React, Flutter      │
├─────────────────────────────────┤
│ Application API                 │
│ Python, Java, Go, or Node.js    │
├─────────────────────────────────┤
│ Prolog reasoning service        │
│ Rules, constraints, explanations│
├─────────────────────────────────┤
│ Database                        │
│ PostgreSQL or graph database    │
└─────────────────────────────────┘
```

Example request:

```json
{
  "student": "sita",
  "semester": "fall"
}
```

The application sends the request to Prolog.

Prolog evaluates:

```prolog
eligible(sita, Course, fall).
```

It returns:

```json
{
  "eligible_courses": [
    "artificial_intelligence"
  ]
}
```

This architecture uses Prolog for the part it handles best: symbolic reasoning.

---

# 17. Recommended Project Progression

A useful sequence for learning is:

1. **Fault diagnosis system**
   Learn facts, rules, and backward chaining.

2. **Course registration advisor**
   Learn universal conditions, explanations, and recursive prerequisites.

3. **Travel route planner**
   Learn recursion, backtracking, and cycle prevention.

4. **Access-control engine**
   Learn tabling and recursive inheritance.

5. **Natural-language command parser**
   Learn DCGs and semantic structures.

6. **Product configuration engine**
   Learn unification and compatibility modeling.

7. **Shift or timetable scheduler**
   Learn CLP(FD), labeling, and optimization.

8. **HTTP recommendation service**
   Learn modules, JSON, validation, APIs, and testing.

The most educational capstone project would be a **university academic advisory system** combining:

* Course rules
* Prerequisite graphs
* Timetable constraints
* Student records
* Degree requirements
* Recommendation explanations
* An HTTP API
* Automated unit tests

