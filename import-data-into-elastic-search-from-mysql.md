# ``mysql-passport-user-sit-all.sh``

``` bash

#!/bin/sh
DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
bin=${DIR}/../bin
lib=${DIR}/../lib

echo '
{
    "type" : "jdbc",
    "jdbc" : {
        "url" : "jdbc:mysql://10.209.44.12:10043/passport",
        "user" : "passport",
        "password" : "passport",

        "sql" : [ {
            "statement" : "select a.id as _id, nick, headface, gender, mobile, email, emailchk, u.createtime as createtime from access a, user u where a.id = u.id"
           } ],

        "elasticsearch" : {
             "cluster" : "elasticsearch",
             "host" : "localhost",
             "port" : 9300
        },
        "index" : "passport",
        "type" : "user"
    }
}
' | java \
    -cp "${lib}/*" \
    org.xbib.tools.Runner \
    org.xbib.tools.JDBCImporter

```