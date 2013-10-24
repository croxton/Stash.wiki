### Including Stash

    if ( ! class_exists('Stash'))
    {
        include_once PATH_THIRD . 'stash/mod.stash.php';
    }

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
    $var = Stash::set('my_var', 'value');

    // set a variable passing the name, value, type and scope as arguments
    $name  = 'my_var';
    $value = 'value';
    $type  = 'snippet';
    $scope = 'user';
    $var = Stash::set($name, $value, $type, $scope);

    // set a variable, passing parameters as an array as the first arg, value as 2nd arg
    $params = array(
        'name'  => 'My_var',
        'scope' => 'site'
    );
    $var = Stash::set($params, $value);

## Parse a template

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