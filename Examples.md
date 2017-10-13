# Examples - bonebroth

by `BoneBroth version 1.0.0-beta3 [build #12 on 2017-10-01T05:01:47Z]
`

## BoneBroth extensions

 * `input.vm`

```

# CSV records
#foreach( $item in $items )
## only the id field is RichValue by default
$item.id.pascal, $item.type, $item.name, $item.value
#end

# Context directives in CSV
@className: $className
@package: $package
@classDescription: $classDescription
@import:
#foreach( $import in $imports ) [$import], #end

@constructorDescription: $constructorDescription
@defaultValue: $defaultValue ## default value of 4th column if necessary


# Getting messages from i18n built-in resources
message( "w.0", "test" ) => $messages.message( "w.0", "test" )
message( ".productName" ) => $m.message( ".productName" )## alias of "messages"


# RichValue
#set( $id = "THREE_WORDS_IDENTIFIER" )## upper chain
#set( $v = $util.enrich($id) )## any string to RichValue
$v.pascal $v.toPascalCase() # pascal case
$v.camel $v.toCamelCase() # camel case
$v.snake $v.toSnakeCase() # snake case
$v.chain $v.toChainCase() # chain case
$v.upper $v.toUpperCase() # upper case
$v.lower $v.toLowerCase() # lower case

#set( $list = $util.enrich("a,b|c") )## list delimiter: "," or "|"
#foreach( $x in $list.list() )[$x.upper]#end #rich values

```

 * `input.csv`

```
@className,BoneBrothExtensions
@classDescription,Examples of BoneBroth extensions
@package,bonebroth
@import,java.io.File
@import,java.util.List
@constructorDescription,The default constructor
@defaultValue,DEFAULT
# id, type, name, value
NAME,String,name,""
DUMMY_FIELD,String,dummy field,
FAILED_COUNT,int,number of failed count,0


```

 * `output`

```

# CSV records
Name, String, name, DEFAULT
DummyField, String, dummy field, DEFAULT
FailedCount, int, number of failed count, 0

# Context directives in CSV
@className: BoneBrothExtensions
@package: bonebroth
@classDescription: Examples of BoneBroth extensions
@import:
 [java.io.File],  [java.util.List], 
@constructorDescription: The default constructor
@defaultValue: $defaultValue 

# Getting messages from i18n built-in resources
message( "w.0", "test" ) => 警告: test
message( ".productName" ) => BoneBroth

# RichValue
ThreeWordsIdentifier ThreeWordsIdentifier # pascal case
threeWordsIdentifier threeWordsIdentifier # camel case
three_words_identifier three_words_identifier # snake case
three-words-identifier three-words-identifier # chain case
THREE_WORDS_IDENTIFIER THREE_WORDS_IDENTIFIER # upper case
three_words_identifier three_words_identifier # lower case

[A][B][C] #rich values


```
## Java Enum class

 * `input.vm`

```
#macro( comma $size $count )#if( $size > $count ), #end#end
package $package;

/**
 * ${classDescription}.
 */
public enum $className {

    #**##foreach( $item in $items )${item.id.pascal}($item.value)#comma( $items.size() $foreach.count )#end;

    private final int number;

    $className(int number) {
        this.number = number;
    }

    public int getNumber() {
        return number;
    }
}
```

 * `input.csv`

```
@className,FaceCard
@classDescription,Enum of FaceCard
@package,bonebroth
ACE,,Ace,1
JACK,,Jack,11
QUEEN,,Queen,12
KING,,King,13

```

 * `output`

```
package bonebroth;

/**
 * Enum of FaceCard.
 */
public enum FaceCard {

    Ace(1), Jack(11), Queen(12), King(13);

    private final int number;

    FaceCard(int number) {
        this.number = number;
    }

    public int getNumber() {
        return number;
    }
}

```
## SQL create table

 * `input.vm`

```
#macro( format $fmt $args )$fmt.format($fmt, $args)#end
create table $className.toUpperCase() (
#foreach( $item in $items )
  #if( $item.value.empty )#set( $defaultDef = "" )#else#set( $defaultDef = "default " + $item.value )#end
  #format( "  %-12s" $item.id.snake ) #format( "%-20s" $item.type ) #format( "%-25s" $defaultDef ), -- $item.name
#end
  primary key(id)
)
```

 * `input.csv`

```
@className,table1
ID,bigint,ID,
COLUMN_1,varchar(64),Column 1,""
CREATED_AT,timestamp not null,Created at,current_timestamp
UPDATED_AT,timestamp not null,Updated at,current_timestamp

```

 * `output`

```
create table TABLE1 (
  id           bigint                                        , -- ID
  column_1     varchar(64)                                   , -- Column 1
  created_at   timestamp not null   default current_timestamp, -- Created at
  updated_at   timestamp not null   default current_timestamp, -- Updated at
  primary key(id)
)

```
