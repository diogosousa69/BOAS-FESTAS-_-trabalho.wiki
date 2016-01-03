
PFont myFont;
float x = 0;
float y = 40;
float vx = 0;
float vy = 0;
float dt = 1.0/30.0;
float gravity = 300;
float restitution = 1;

void setup() {
  size(250, 500);
  frameRate(60);
  smooth();
  myFont = createFont("FFScala",30);
  textFont(myFont);
}

void draw() {
  fill(0,0,0,60);
  rect(0,0,width,height);
  fill(255);
  text("FELIZ ANO NOVO", x, y);
  vy += gravity*dt;
  x += vx*dt;
  y += vy*dt;
  if (x < 0){
    x = 0;
    vx *= -restitution;
  } else if (x > width-100){
    //The 100 here is roughly the width
    //of the text
    x = width-100;
    vx *= -restitution;
  }
  if (y > height){
    y = height;
    vy *= -restitution;
  }
}