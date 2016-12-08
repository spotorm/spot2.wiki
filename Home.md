        $result = $mapper->query(
            'SELECT * FROM user WHERE state IN (?)',
            [
                ['pending', 'active']
            ],
            [
                Connection::PARAM_STR_ARRAY
            ]
        );
