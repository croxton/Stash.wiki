Stash defines the following extensions hooks for use in your extensions, or in [[Mustash plugins]].

### stash_delete($data)

#### Arguments
**$data** (array) — an associative array defining a Stash variable.

        array(
            'key_name'      => $key_name, // string/boolean
            'key_label'     => $key_label, // string/boolean
            'bundle_id'     => $bundle_id, // integer
            'session_id'    => $session_id, // integer
            'site_id'       => $site_id // integer
        )

How the extension is called in Stash:

        // -------------------------------------
        // 'stash_delete' hook
        // -------------------------------------
        if ($this->EE->extensions->active_hook('stash_delete') === TRUE)
        {
            $this->EE->extensions->call('stash_delete', array(
                'key_name'      => $key_name, 
                'key_label'     => $key_label, 
                'bundle_id'     => $bundle_id, 
                'session_id'    => $session_id, 
                'site_id'       => $site_id
            ));
        }

