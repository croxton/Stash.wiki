### Including Stash

    if ( ! class_exists('Stash'))
    {
        include_once PATH_THIRD . 'stash/mod.stash.php';
    }

## Getting variables

    // get a variable
    $var = Stash::get('my_name');

    // get a variable passing the name, type and scope as arguments
    $name = 'my_var';
    $type = 'snippet';
    $scope = 'user';
    $var = Stash::get($name, $type, $scope);

    // get a variable, passing parameters as an array
    $params = array(
        'name'  => 'My_var',
        'scope' => 'site'
    );
    $var = Stash::get($params);