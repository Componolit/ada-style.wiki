## Package

### Specification without aspects

```Ada
package Foo is
   <declarations>
end Foo;
```

### Specification with aspects

```Ada
package Foo with
   SPARK_Mode
is
   <declarations>
end Foo;
```

### Body

```Ada
package body Foo is
   <declarations>
begin
   <statements>
end Foo;
```

## Subprograms

### Specification with one-line parameters

```Ada
procedure Foo (A : Natural; B : Natural) with
  Pre  => True,
  Post => True;

function Bar (A : Natural; B : Natural) return Natural with
  Pre  => True,
  Post => True;
```

### Specification with multi-line parameters

```Ada
procedure Foo (A : Natural;
               B : Natural) with
  Pre  => True,
  Post => True;

function Bar (A : Natural;
              B : Natural) return Natural with
  Pre  => True,
  Post => True;
```

### Body

```Ada
procedure Foo is
   <declarations>
begin
   <statements>
end Foo;

function Bar return <type_name> is
   <declarations>
begin
   <statements>
end Bar;
```

### Combined


```Ada
procedure Foo (A : Natural;
               B : Natural) with
  Pre  => True,
  Post => True
is
   <declarations>
begin
   <statements>
end Bar;

function Bar (A : Natural;
              B : Natural) return Natural with
  Pre  => True,
  Post => True
is
   <declarations>
begin
   <statements>
end Bar;
```

## If-Conditions

### With one-line condition

```Ada
if <condition> then
   <statements>
end if;
```

### With multi-line condition

```Ada
if
   (((<condition>
     and then <condition>)
    or else <condition>)
   and then <condition>)
then
   <statements>
end if;
```