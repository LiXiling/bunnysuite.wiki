Der Algorithmus für die Hüpf-Routine; Initialwerte: speedX = [0,5), speedY = [-2.5,2.5), gravity = 0.5
```
this.x += this.speedX;
this.y += this.speedY;
this.speedY += gravity;
	  
if (this.x < minX) {
	this.speedX *= -1;
	this.x = minX;
} else if (this.x > maxX) {
	this.speedX *= -1;
	this.x = maxX;
}

if (this.y > maxY) {
	this.speedY *= -0.8;
	if (Std.random(2) == 1) { //50% Random-Chance
	  this.speedY -= 3 + Math.random() * 4; //Random-Wert zwischen 3 und 7
	}
	this.y = maxY;
} else if (this.y < minY) {
	this.speedY = 0;
	this.y = minY;
}
```