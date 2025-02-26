/*lesson3 Buildin types*/

/* numeric */

int a = 2;
double b = 2.2;
double c = 1.0;

double sum = b + c;




/*Strings */


String s1 = 'Are the same ';
String s2 = "Are the same too";

String resultS = s1 + s1;

/* Boolean */

bool no = false;
bool yes = true;


/* Lists */

List list1 = [0, 1, 2, 2.0];
List<int> list2 = [0, 1, 2];
List list4 = [];

List list5 = [0, 1, 2];

/*Set*/

Set set = {0, 1, 2, 3};


Set<int> set1 = {0, 1, 2, 3};

/*map*/

var map = {
  "a" : 1,
  "b" : 2,
  "c" : 33.3
};

Map<String, dynamic>  map2 = {
  "a" : 1,
  "b" : 2,
  "c" : "Str"
};


List<Map<String, String>> listWithMap = [];



int getFinalValue()=>1;

int getFinalValueLong() {
  return 1;
}


void addValueForList2(int param1){
  list2.add(param1);
}

/* Null safety exresion */


void addValueForListWithMap({String? name, String? value}){
  listWithMap.add({
   name! : value!
   });
}


void anotherFunction(String? name){
  print(name);
}



void topFunction(Function()? lowerFunction){
  print("I'm top function");
  lowerFunction!();
}



final int fn = getFinalValue();

const String STR = "SETTIGNS";


void main() {
  dynamic f  = 'Joe';
  var var1 = 1;
  
  f = 2;

  var1  = 22;
  
  print("The result of dynamic f");

  print(f);


  print("The result of var is ");
  print(var1);
  
  

  print(sum);
  print(resultS);

  if(yes) {
    print("Say yes!");
 }

  if(no){
    print("Say no!");
  }

  list2.add(22);
  list4.add('Hello');
  list4.add(56);

  //list2.add('232');
  

  print(set);
  print(map);
  
  print(fn);
  
  print(list2);
  
  print(list4);


  listWithMap.add(
    {
      "name" : "Asan",
      "lastName" : "Asanov"
    }
  );

  print("What is your name and last name?");
  print(listWithMap);


 addValueForList2(5666);

 addValueForListWithMap(name : "name" , value : "Mr.Uson");
  
 print(list2);


 print("The last value of listWithMap");
  
  print(listWithMap);

  
  topFunction((){
    print("I'm lower function!");
  });


  anotherFunction(null);

}