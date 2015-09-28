### Including and instantiating Stash

    if ( ! class_exists('Stash'))
    {
        include_once PATH_THIRD . 'stash/mod.stash.php';
    }

    $stash = new Stash(TRUE); // instantiate with initialising

### Getting variables

    // get a variable
    $var = $stash->get('my_var');

    // get a variable passing the name, type and scope as arguments
    $name  = 'my_var';
    $type  = 'snippet';
    $scope = 'user';
    $var = $stash->get($name, $type, $scope);

    // get a variable, passing parameters as an array
    $params = array(
        'name'  => 'my_var',
        'scope' => 'site'
    );
    $var = $stash->get($params);

### Setting variables

    // set a variable
    $stash->set('my_var', 'value');

    // set a variable passing the name, value, type and scope as arguments
    $name  = 'my_var';
    $value = 'value';
    $type  = 'snippet';
    $scope = 'user';
    $stash->set($name, $value, $type, $scope);

    // set a variable, passing parameters as the 1st arg, value as 2nd arg
    $params = array(
        'name'  => 'my_var',
        'scope' => 'site'
    );
    $stash->set($params, $value);

### Parse a template

    $stash->parse($params, $template);

### Unset / destroy

    // unset a variable, passing the name, type and scope as arguments
    $stash->destroy($name, $type, $scope);

    // pass parameters as an array
    $stash->destroy($params);

### Get a list

    // retrieve a list as an array, passing the name, type and scope as arguments
    $list = $stash->rebuild_list($name, $type, $scope);

    // retrieve a list as an array, passing parameters as an array
    $list = $stash->rebuild_list($params);

### Set a list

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
	$list = $stash->flatten_list($list);

	// set as a variable
	$stash->set('my_list', $list);
