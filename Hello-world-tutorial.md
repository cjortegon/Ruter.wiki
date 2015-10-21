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

And these attributes:

	private Map map;
	private Simulation simulation;
	private PathSection firstSection;

First create one method where all the painting is going to be done:

`public void paintCanvas(Graphics g)`

Create one method named `public void initWindow()` with the following code:

	setSize(windowSize);

	ScrollPane scroll = new ScrollPane();
	Dimension screenSize = Toolkit.getDefaultToolkit().getScreenSize();
	scroll.setPreferredSize(new Dimension((int) (screenSize.width * 0.8), (int) (screenSize.height * 0.8)));
	JPanel panelToDraw = new JPanel() {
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

The first simulation object you need to interact with is Map. One instance of this class is mandatory for any kind of simulation. Create one method named `public void initSimulation()` and put the following code on it:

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
	
	simulation = new Simulation(this, map, null, simulationSize.width, simulationSize.height, FRAME_TIME);

(Under construction, will be available by October 26, 2015)

## Source

All the source from this tutorial is available at Example/src/helloworld