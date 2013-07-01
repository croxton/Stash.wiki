Stash defines the following extensions hooks for use in your extensions, or in [[Mustash plugins]].

### stash_delete($data)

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


