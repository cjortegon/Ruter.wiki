## Requirements

None special requirements for this 10 minutes tutorial. Just clone the project, start a new Java project in your preferred IDE and add Ruter as reference. All the following code has been committed into helloworld package in Examples project.

### Import into Eclipse

Importing this project into eclipse please go to File > New > Java Project and uncheck the option 'Use default location'.

## Tutorial

Ruter was designed to work with or without graphical interface. For this tutorial we are going to work with a graphical interface. There so create a new class called Main and extend it from JFrame. There are many ways to implement a JFrame in java, you can use the one you prefer, or you can use the one showed bellow.

First of all create these constants:

	private static final Dimension simulationSize = new Dimension(1000, 1000);
	private static final Dimension windowSize = new Dimension(900, 600);
	private static final long FRAME_TIME = Simulation.ACCURACY_HIGH;
	private static final int NUMBER_OF_VEHICLES = 10;

And these attributes:

	private Map map;
	private Simulation simulation;
	private PathSection firstSection;
	private JPanel panelToDraw;

First create one method where all the painting is going to be done:

`public void paintCanvas(Graphics g)`

Create one method named `public void initWindow()` with the following code:

	setSize(windowSize);

	ScrollPane scroll = new ScrollPane();
	Dimension screenSize = Toolkit.getDefaultToolkit().getScreenSize();
	scroll.setPreferredSize(new Dimension((int) (screenSize.width * 0.8), (int) (screenSize.height * 0.8)));
	panelToDraw = new JPanel() {
		public void paintComponent(Graphics g) {
			super.paintComponent(g);
			paintCanvas(g);
		}
	};
	panelToDraw.setPreferredSize(simulationSize);
	scroll.add(panelToDraw);
	add(scroll);
	setDefaultCloseOperation(EXIT_ON_CLOSE);
	setVisible(true);

The first simulation object you need to interact with is Map. One instance of this class is mandatory for any kind of simulation. The parameters for its creation are width, height and grid size, witch means how big will be the grid to place objects. Take in count that all your model dimensions must be related, so if you consider to use meters in your Map dimensions, you should use the same units and its derivatives (i.e. m/s) for the vehicles and all the other mapped objects. If you use a big dimension for your map, use a grid size that doesn't divide the map in a too big matrix, that would affect the memory in the simulation and its performance. Create one method named `public void initSimulation()` and put the following code on it:

	map = new Map(simulationSize.width, simulationSize.height, 10);
	try {
		firstSection = map.makePath(80, 10, 2.5, 2, 3);
		map.makePath(150, 10, 2.5, 2, 3);
		map.makePath(160, 10, 2.5, 2, 3);
		map.makePath(180, 20, 2.5, 2, 3);
		map.makePath(190, 40, 2.5, 2, 3);
		map.makePath(190, 60, 2.5, 2, 3);
		map.makePath(180, 80, 2.5, 2, 3);
		map.makePath(160, 90, 2.5, 2, 3);
		map.makePath(140, 90, 2.5, 2, 3);
		map.makePath(120, 80, 2.5, 2, 3);
		map.makePath(110, 60, 2.5, 2, 3);
		map.makePath(110, 40, 2.5, 2, 3);
		map.makePath(120, 20, 2.5, 2, 3);
		map.makePath(140, 10, 2.5, 2, 3);
		map.makePath(150, 10, 2.5, 2, 3);
		map.finishMap();
	} catch (MapException e) {}
	
	simulation = new Simulation(panelToDraw, map, null, simulationSize.width, simulationSize.height, FRAME_TIME);

In the constructor of the class call the methods `initWindow` and `initSimulation` in that order. From the method `paintCanvas` that you created before, lets call the simulation paint method like this: `simulation.repaint(g, 4)` where the number 4 means how many pixels should the render use for each dimension unit of your objects. Now run the code and you should see something like this:

![](https://dl.dropboxusercontent.com/u/13898729/ruter_wiki/t1ss1.png)

Now lets add some Vehicles to our simulation, but first we must create a class that implements Driver interface. That is because Vehicles can only run if they have a Driver, simulation even fails in run time if this happens.

Create the class called `MyDriver` and implement the methods from Driver interface. In the method `obtainVehicle` you should save the instance of the Vehicle that is associated to your defined Driver.

	private Vehicle vehicle;

	@Override
	public void obtainVehicle(Vehicle vehicle) {
		this.vehicle = vehicle;
	}

In the method drive you should implement your driving logic. But first lets create the constructor for our Driver:

	private PathSection section;
	private double nextX, nextY;
	private int lane;

	public MyDriver(PathSection section) {
		this.section = section;
		this.lane = 2;
		this.nextX = section.getLaneEndX(lane);
		this.nextY = section.getLaneEndY(lane);
	}

Add also these constants to the class:

	private static final double MAX_ANGLE_RANGE = Math.PI * 1.5;
	private static final double SPEED_LIMIT = 16;
	private static final double CHANGING_LIMIT = SPEED_LIMIT / 2;
	private static final double TURNING_ANGLE = Math.PI;

Now implement the `drive` method:

	@Override
	public void drive(double frameDuration) {

		this.vehicle.speed = SPEED_LIMIT;

		double distance = Geometry.distance(vehicle.x, vehicle.y, nextX, nextY);
		if(distance < CHANGING_LIMIT) {
			if(section.getNext() == null) {
				if(section.adjacents != null) {
					this.section = section.adjacents.get(0);
				}
			} else
				this.section = section.getNext();
			this.nextX = section.getLaneEndX(lane);
			this.nextY = section.getLaneEndY(lane);
		}

		this.vehicle.autoDrive(nextX, nextY, TURNING_ANGLE * frameDuration, MAX_ANGLE_RANGE);
	}

This implementation uses the _autoDrive_ method from Vehicle, so you only have to focus in the _nextX_ and _nextY_ the Vehicle should be following. Alright that's all for now in the Driver implementation, now we populate the simulation with some Vehicles that are going to be driven by `MyDriver` class. So get back to our Main class and go to the end of the method `initSimulation` and add the following code:

	Color colors[] = {Color.blue, Color.cyan, Color.red, Color.black, Color.white, Color.green, Color.yellow, Color.pink};
	Random random = new Random();
	for (int i = 0; i < NUMBER_OF_VEHICLES; i++) {
		Vehicle v = new Vehicle((i % 10)*2.5 + 5, 2.5 * (i/10) + 5, 2, 1, 1.5, 0);
		v.putDriver(new MyDriver(firstSection));
		simulation.addVehicle(v, colors[random.nextInt(12345) % colors.length]);
	}

And finally to make all the magic happens invoke the _start()_ method in the _Simulation_ object.

(Under construction, will be available by November 3, 2015)

## Source

All the source from this tutorial is available at Example/src/helloworld