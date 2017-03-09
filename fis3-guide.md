# fis3 guide
## fis3 cli
### fis3 init <template> [options]
|scanffold with specified template

options
1. -h,--help
2. -r,--root <path>  |set project rrot path
3. --token  |private token

### fis3 install [options] <components...>
|install components

options
1. -h,--help
2. --save  |save component(s) dependencies to 'component.json' file
3. -r,--root <path>  |set project root
4. --verbose  |enable verbose mode
5. --download-gitlab-from-svn   |you don't need this

### fis3 release [media name]
|build and deploy your project

options
1. -h,help
2. -d,--dest <path>  |release output destination
3. -l,--lint  |with lint
4. -w,--watch  |monitor the changes of project
5. -L,live  |automatically reload your browser
6. -c,--clean  |clean compile cache
7. -r,--root <path>  |specify project root
8. -f,--file <filename>  |specify the file path of 'fis-conf.js'
9. --no-color  |disable colored output
10. --verbose  |enable verbose mode

### fis3 server <command> [options]
|launch a server

commands
1. start  |start server
2. stop  |shutdown server
3. restart  |restart server
4. info  |output server info
5. open  |open document root directory  |clear files in document root
6. clean  |clean files in document root

options
1. --h,--help
2. -p,--port
3. --root <path>  |document root
4. --www <path>  |alias for --root
5. --type  |specify server type
6. --timeout <seconds>  |start timeout
7. --https
8. --no-browse  |do not open a webserver
9. --no-daemon  |do not run in background
10. --include <glob>  |clean include filter
11. --exclude <glob>  |clean exclude filter
12. --qrcode  |output the address width qrcode

### fis3 inspect [media name]
|inspect the result of fis.match

options
1. -h,--help
2. ---files  |specify files to be inspected

##fis config
### fis-conf.js
**usually used API**
1. fis.match(selector,props)

    selector | 配置文件路径glob规则
    
    props | 编译规则属性
2. fis.media()
    提供多重状态功能，比如有些配置是仅供开发环境下使用，有些则是仅供生产环境使用的。

**operate all kinds of files**

1. complile files
    ```
    fis.macth('**/*.scss',{
        rExt:'.css',
        parser:fis.plugin('node-sass',{
            // fis-parser-less-2.x option
        })
    });
    ```
    file type & plugin
    
    - less | fis-parser-less-2.x
    - sass | fis-parser-node-sass
    - es6 | es6-babel  
2. resource locate
    默认时只是对资源先谷底路径修改成了绝对路径。可配置资源定位，轻松地分离开发路径和部署路径。
    ```
    fis.match('*.{png,js,css}',{
        release:'/static/$0'
    })
    ```    
3. use hash
    在开启强缓存时，给资源文件的URL添加MD5戳，使浏览器刷新缓存。
    ```
    fis.match('*.{js,css,png}',{
        useHash:true
    });
    ```   
4. CssSprite -- merge images
    fis3会对css中路径带`?_sprite`的图片进行合并。分配到`useSprite:true`的css文件才会被处理。
    ```
    li.list-1::before{
        background-image:url('./img/list-1.png?_sprite');
    }
    li:list-2::before{
        background:url('./img/list-2.png?_sprite');
    }
    ```
    ```
    fis.match('::package',{
        spriter.fis.plugin('csssprites')
    });
    fis.match('*.css',{
        useSprite:true
    })
    ```
5.  compress  files
    - css | fis-optimizer-clean-css(width fis3)
    
    ```
    fis.match('*.js',function(){
        useHash:false,
        optimizer:fis.plugin('clean-css',{
            // clean-css option
        })
    });
    ```
    - js |fis-optimizer-uglify-js
    ```
    fis.match('*.js',{
        useHash:false,
        optimizer:fis.plugin('uglify-js',{
          // fis-opztimizer-uglify-js option
        })
    })
    ```
    - html |fis-optimizer-html-minifier
    ```
    fis.match('*.html',{
        optimizer:fis.plugin('htnl-minifier')
    });
    ```
6. use js framework
    - angular
    - react
    - react-redux
    - vue

7. use amd or cmd
    - use amd
    - use sea.js
    