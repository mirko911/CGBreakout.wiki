**Ball**
* 	Qpoint position
* 	float radius
* 	QVector2D velocity

**Brick**
* 	float width
* 	float height
* 	float depth
* 	QPoint position
* 	float health
* 	bool isDead
	
**Player**
* 	int lifes
* 	Platform platform;

**Platform**
* 	float width;
* 	QPoint position


enum itemTypes{SCORE, NEWLIFE, NEWBALL, NEXTLEVEL, SLOWDOWN, WIDEPLATFORM,
				SPEEDUP, SHRINKPLATFORM}
	
**ItemDrop**
* itemType type
* int value
* QPoint position;
* QVector2D velocity;
* setPosition();
* itemType getType();
* int getValue();
* QVector2D getVelocity();
	

**Game**
* 	vector<Brick> bricks
* 	vector<Ball> balls;
* 	vector<ItemDrop> activeItems;
* 	Platform platform;
* 	Player player;
* 	init
* 	run

		//update platform position
		//update ball position
		//check collision
		//check if all ball positions are under platform position
		//IF yes
		//		substract life
		//IF only one
		//		substract ball
		//IF no
		//		update score
		
			
	
		//IF no
		//		update score
		
	