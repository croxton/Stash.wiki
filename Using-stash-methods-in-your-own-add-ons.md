### Including Stash

    if ( ! class_exists('Stash'))
    {
        include_once PATH_THIRD . 'stash/mod.stash.php';
    }

### ee() vs $this->EE

When you use Stash methods in your own add-on you should call them _statically_. When you do so the scope of `$this` when referenced in the Stash object instance is **in the calling class**. Hence, if you declare an instance of EE as a property of your own class that's actually what Stash will use when it calls various ExpressionEngine class methods. Currently for backwards compatibility Stash accesses the EE object instance via `$this->EE` rather than `ee()`, therefore you should instantiate EE like this in your own class to avoid errors:

    $this->EE = get_instance();

## Getting variables

    // get a variable
    $var = Stash::get('my_var');

    // get a variable passing the name, type and scope as arguments
    $name  = 'my_var';
    $type  = 'snippet';
    $scope = 'user';
    $var = Stash::get($name, $type, $scope);

    // get a variable, passing parameters as an array
    $params = array(
        'name'  => 'my_var',
        'scope' => 'site'
    );
    $var = Stash::get($params);

## Setting variables

    // set a variable
    Stash::set('my_var', 'value');

    // set a variable passing the name, value, type and scope as arguments
    $name  = 'my_var';
    $value = 'value';
    $type  = 'snippet';
    $scope = 'user';
    Stash::set($name, $value, $type, $scope);

    // set a variable, passing parameters as the 1st arg, value as 2nd arg
    $params = array(
        'name'  => 'My_var',
        'scope' => 'site'
    );
    Stash::set($params, $value);

## Parse a template or string

    Stash::parse($params, $template);

## Unset / destroy

    // unset a variable, passing the name, type and scope as arguments
    Stash::destroy($name, $type, $scope);

    // pass parameters as an array
    Stash::destroy($params);

## Get a list

    // retrieve a list as an array, passing the name, type and scope as arguments
    $list = Stash::rebuild_list($name, $type, $scope);

    // retrieve a list as an array, passing parameters as an array
    $list = Stash::rebuild_list($params);

## Set a list

	// format your list as a multidimensional array of arrays
	$list = array(
		array(
			'title' => 'Apple',
			'color' => 'green',
			'type'	=> 'fruit'
		),
		array(
			'title' => 'Banana',
			'color' => 'yellow',
			'type'	=> 'fruit'
		),
		array(
			'title' => 'Broccoli',
			'color' => 'green',
			'type'	=> 'vegetable'
		),
	);

	// 'flatten' your list into a specially formatted string that can be used by Stash
	$list = Stash::flatten_list($list);

	// set as a variable
	Stash::set('my_list', $list);
