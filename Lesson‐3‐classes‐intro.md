/*lesson3 OOP Classes*/


class Car{
  
  Car(this.maxSpeed);
  
  final int maxSpeed;
  
  String? unit;
  
  int getMaxSpeed(){
    return maxSpeed;
  }
   
  void setUnit(String unit){
    this.unit = unit;
  }
}

class Toyota extends Car{
  Toyota(super.maxSpeed){
    this.unit = "km/h";
  }
  
  void printSpeedWithUnit(){
    print("The speed of Toyota car is  " + maxSpeed.toString() + " " + unit!);
  }
}

abstract class ICar{
  int getMaxSpeed();
  void printSpeedWithUnit();
}


class Honda extends ICar{
  Honda(this.maxSpeed){
    unit = "km/h";
  }
  final int maxSpeed;
  String? unit;
  int getMaxSpeed(){
    return maxSpeed;
  }
  void printSpeedWithUnit(){
    print("The speed of Honda car is  " + maxSpeed.toString() + " " + unit!);
  }
}


class MiniCooper extends ICar{
  MiniCooper(this.maxSpeed){
    unit = "ml/h";
  }
  final int maxSpeed;
  String? unit;
  int getMaxSpeed(){
    return maxSpeed;
  }
  void printSpeedWithUnit(){
    print("The speed of MiniCooper car is  " + maxSpeed.toString() + " " + unit!);
  }
}



void main() {

  Car toyota =  Car(220);
  Car bmw = Car(300);
  Car dodge = Car(300);

  Toyota  realToyota = Toyota(230);
  
  
  ICar miniCooper  = Honda(180);
  
  
  ICar subaru = MiniCooper(280);
  
  
  miniCooper = subaru;
  
  
  miniCooper.printSpeedWithUnit();

}
