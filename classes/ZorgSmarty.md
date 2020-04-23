`includes/smarty.inc.php`

---

## ZorgSmarty




#### Package
zorg\Smarty




#### author
* IneX
#### date
* 03.01.2016
#### version
* `1.0` 

### Overview

#### Public Properties
[#_cache_include()](_cache_include) | [#_cache_including()](_cache_including) | [#_cache_info()](_cache_info) | [#_cache_serials()](_cache_serials) | [#_compile_id()](_compile_id) | [#_conf_obj()](_conf_obj) | [#_config()](_config) | [#_dir_perms()](_dir_perms) | [#_file_perms()](_file_perms) | [#_foreach()](_foreach) | [#_inclusion_depth()](_inclusion_depth) | [#_plugins()](_plugins) | [#_reg_objects()](_reg_objects) | [#_sections()](_sections) | [#_smarty_debug_id()](_smarty_debug_id) | [#_smarty_debug_info()](_smarty_debug_info) | [#_smarty_md5()](_smarty_md5) | [#_smarty_vars()](_smarty_vars) | [#_tag_stack()](_tag_stack) | [#_tpl_vars()](_tpl_vars) | [#_version()](_version) | [#autoload_filters()](autoload_filters) | [#cache_dir()](cache_dir) | [#cache_handler_func()](cache_handler_func) | [#cache_lifetime()](cache_lifetime) | [#cache_modified_check()](cache_modified_check) | [#caching()](caching) | [#compile_check()](compile_check) | [#compile_dir()](compile_dir) | [#compile_id()](compile_id) | [#compiler_class()](compiler_class) | [#compiler_file()](compiler_file) | [#config_booleanize()](config_booleanize) | [#config_class()](config_class) | [#config_dir()](config_dir) | [#config_fix_newlines()](config_fix_newlines) | [#config_overwrite()](config_overwrite) | [#config_read_hidden()](config_read_hidden) | [#debug_tpl()](debug_tpl) | [#debugging()](debugging) | [#debugging_ctrl()](debugging_ctrl) | [#default_modifiers()](default_modifiers) | [#default_resource_type()](default_resource_type) | [#default_template_handler_func()](default_template_handler_func) | [#error_reporting()](error_reporting) | [#force_compile()](force_compile) | [#left_delimiter()](left_delimiter) | [#php_handling()](php_handling) | [#plugins_dir()](plugins_dir) | [#recur_allowed_tpls()](recur_allowed_tpls) | [#recur_handler()](recur_handler) | [#request_use_auto_globals()](request_use_auto_globals) | [#request_vars_order()](request_vars_order) | [#right_delimiter()](right_delimiter) | [#secure_dir()](secure_dir) | [#security()](security) | [#security_settings()](security_settings) | [#template_dir()](template_dir) | [#trusted_dir()](trusted_dir) | [#use_sub_dirs()](use_sub_dirs) | 
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [_compile_resource()](#_compile_resource) | [_compile_source()](#_compile_source) | [_dequote()](#_dequote) | [_eval()](#_eval) | [_fetch_resource_info()](#_fetch_resource_info) | [_get_auto_filename()](#_get_auto_filename) | [_get_auto_id()](#_get_auto_id) | [_get_compile_path()](#_get_compile_path) | [_get_filter_name()](#_get_filter_name) | [_get_plugin_filepath()](#_get_plugin_filepath) | [_include()](#_include) | [_is_compiled()](#_is_compiled) | [_parse_resource_name()](#_parse_resource_name) | [_process_compiled_include_callback()](#_process_compiled_include_callback) | [_read_file()](#_read_file) | [_run_mod_handler()](#_run_mod_handler) | [_smarty_cache_attrs()](#_smarty_cache_attrs) | [_smarty_include()](#_smarty_include) | [_trigger_fatal_error()](#_trigger_fatal_error) | [_unlink()](#_unlink) | [append()](#append) | [append_by_ref()](#append_by_ref) | [assign()](#assign) | [assign_by_ref()](#assign_by_ref) | [clear_all_assign()](#clear_all_assign) | [clear_all_cache()](#clear_all_cache) | [clear_assign()](#clear_assign) | [clear_cache()](#clear_cache) | [clear_compiled_tpl()](#clear_compiled_tpl) | [clear_config()](#clear_config) | [compile()](#compile) | [config_load()](#config_load) | [display()](#display) | [fetch()](#fetch) | [get_config_vars()](#get_config_vars) | [get_registered_object()](#get_registered_object) | [get_template_vars()](#get_template_vars) | [is_cached()](#is_cached) | [load_filter()](#load_filter) | [register_block()](#register_block) | [register_compiler_function()](#register_compiler_function) | [register_function()](#register_function) | [register_modifier()](#register_modifier) | [register_object()](#register_object) | [register_outputfilter()](#register_outputfilter) | [register_postfilter()](#register_postfilter) | [register_prefilter()](#register_prefilter) | [register_resource()](#register_resource) | [template_exists()](#template_exists) | [trigger_error()](#trigger_error) | [unregister_block()](#unregister_block) | [unregister_compiler_function()](#unregister_compiler_function) | [unregister_function()](#unregister_function) | [unregister_modifier()](#unregister_modifier) | [unregister_object()](#unregister_object) | [unregister_outputfilter()](#unregister_outputfilter) | [unregister_postfilter()](#unregister_postfilter) | [unregister_prefilter()](#unregister_prefilter) | [unregister_resource()](#unregister_resource) | 



### Properties

#### _cache_include

name of optional cache include file


`public` `$_cache_include : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _cache_including

indicate if the current code is used in a compiled
include


`public` `$_cache_including : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _cache_info

info that makes up a cache file


`public` `$_cache_info : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _cache_serials

cache serials


`public` `$_cache_serials : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _compile_id

for different compiled templates


`public` `$_compile_id : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _conf_obj

configuration object


`public` `$_conf_obj : \Config_file`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _config

loaded configuration settings


`public` `$_config : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _dir_perms

default dir permissions


`public` `$_dir_perms : int`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _file_perms

default file permissions


`public` `$_file_perms : int`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _foreach

keeps track of foreach blocks


`public` `$_foreach : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _inclusion_depth

current template inclusion depth


`public` `$_inclusion_depth : int`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _plugins

table keeping track of plugins


`public` `$_plugins : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _reg_objects

registered objects


`public` `$_reg_objects : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _sections

keeps track of sections


`public` `$_sections : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _smarty_debug_id

text in URL to enable debug mode


`public` `$_smarty_debug_id : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _smarty_debug_info

debugging information for debug console


`public` `$_smarty_debug_info : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _smarty_md5

md5 checksum of the string &#039;Smarty&#039;


`public` `$_smarty_md5 : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _smarty_vars

stores run-time $smarty.* vars


`public` `$_smarty_vars : null|array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _tag_stack

keeps track of tag hierarchy


`public` `$_tag_stack : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _tpl_vars

where assigned template vars are kept


`public` `$_tpl_vars : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### _version

Smarty version number


`public` `$_version : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### autoload_filters

This indicates which filters are automatically loaded into Smarty.


`public` `$autoload_filters : array`
* Inherited from [\Smarty](classes/Smarty)

Array: array of filter names
#### cache_dir

The name of the directory for cache files.


`public` `$cache_dir : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### cache_handler_func

The function used for cache file handling. If not set, built-in caching is used.


`public` `$cache_handler_func : null|string`
* Inherited from [\Smarty](classes/Smarty)

Array: function name
#### cache_lifetime

This is the number of seconds cached content will persist.

> <ul>
 <li>0 = always regenerate cache</li>
 <li>-1 = never expires</li>
</ul>
`public` `$cache_lifetime : int`
* Inherited from [\Smarty](classes/Smarty)

Array
#### cache_modified_check

Only used when $caching is enabled. If true, then If-Modified-Since headers
are respected with cached content, and appropriate HTTP headers are sent.

> This way repeated hits to a cached page do not send the entire page to the
client every time.
`public` `$cache_modified_check : bool`
* Inherited from [\Smarty](classes/Smarty)

Array
#### caching

This enables template caching.

> <ul>
 <li>0 = no caching</li>
 <li>1 = use class cache_lifetime value</li>
 <li>2 = use cache_lifetime in cache file</li>
</ul>
`public` `$caching : int`
* Inherited from [\Smarty](classes/Smarty)

Array
#### compile_check

This tells Smarty whether to check for recompiling or not. Recompiling
does not need to happen unless a template or config file is changed.

> Typically you enable this during development, and disable for
production.
`public` `$compile_check : bool`
* Inherited from [\Smarty](classes/Smarty)

Array
#### compile_dir

The directory where compiled templates are located.


`public` `$compile_dir : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### compile_id

Set this if you want different sets of compiled files for the same
templates. This is useful for things like different languages.

> Instead of creating separate sets of templates per language, you
set different compile_ids like 'en' and 'de'.
`public` `$compile_id : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### compiler_class

The class used for compiling templates.


`public` `$compiler_class : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### compiler_file

The file that contains the compiler class. This can a full
pathname, or relative to the php_include path.


`public` `$compiler_file : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### config_booleanize

This tells whether or not to automatically booleanize config file variables.

> If enabled, then the strings "on", "true", and "yes" are treated as boolean
true, and "off", "false" and "no" are treated as boolean false.
`public` `$config_booleanize`
* Inherited from [\Smarty](classes/Smarty)


#### config_class

The class used to load config vars.


`public` `$config_class : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### config_dir

The directory where config files are located.


`public` `$config_dir : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### config_fix_newlines

This tells whether or not automatically fix newlines in config files.

> It basically converts \r (mac) or \r\n (dos) to \n
`public` `$config_fix_newlines`
* Inherited from [\Smarty](classes/Smarty)


#### config_overwrite

This tells if config file vars of the same name overwrite each other or not.

> if disabled, same name variables are accumulated in an array.
`public` `$config_overwrite`
* Inherited from [\Smarty](classes/Smarty)


#### config_read_hidden

This tells whether hidden sections [.foobar] are readable from the
tempalates or not. Normally you would never allow this since that is
the point behind hidden sections: the application can access them, but
the templates cannot.


`public` `$config_read_hidden`
* Inherited from [\Smarty](classes/Smarty)


#### debug_tpl

This is the path to the debug console template. If not set,
the default one will be used.


`public` `$debug_tpl : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### debugging

If debugging is enabled, a debug console window will display
when the page loads (make sure your browser allows unrequested
popup windows)


`public` `$debugging : bool`
* Inherited from [\Smarty](classes/Smarty)

Array
#### debugging_ctrl

This determines if debugging is enable-able from the browser.

> <ul>
 <li>NONE => no debugging control allowed</li>
 <li>URL => enable debugging when SMARTY_DEBUG is found in the URL.</li>
</ul>
`public` `$debugging_ctrl : string`
* Inherited from [\Smarty](classes/Smarty)

Array
**See also**
- [](http://www.foo.dom/index.php?SMARTY_DEBUG)
#### default_modifiers

This is a list of the modifiers to apply to all template variables.

> Put each modifier in a separate array element in the order you want
them applied. example: <code>array('escape:"htmlall"');</code>
`public` `$default_modifiers : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### default_resource_type

This is the resource type to be used when not specified
at the beginning of the resource path. examples:
$smarty-&gt;display(&#039;file:index.tpl&#039;);
$smarty-&gt;display(&#039;db:index.tpl&#039;);
$smarty-&gt;display(&#039;index.tpl&#039;); // will use default resource type
{include file=&quot;file:index.tpl&quot;}
{include file=&quot;db:index.tpl&quot;}
{include file=&quot;index.tpl&quot;} {* will use default resource type *}


`public` `$default_resource_type : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### default_template_handler_func

If a template cannot be found, this PHP function will be executed.

> Useful for creating templates on-the-fly or other special action.
`public` `$default_template_handler_func : string`
* Inherited from [\Smarty](classes/Smarty)

Array: function name
#### error_reporting

When set, smarty does uses this value as error_reporting-level.


`public` `$error_reporting : int`
* Inherited from [\Smarty](classes/Smarty)

Array
#### force_compile

This forces templates to compile every time. Useful for development
or debugging.


`public` `$force_compile : bool`
* Inherited from [\Smarty](classes/Smarty)

Array
#### left_delimiter

The left delimiter used for the template tags.


`public` `$left_delimiter : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### php_handling

This determines how Smarty handles &quot;&lt;?php ... ?&gt;&quot; tags in templates.

> possible values:
<ul>
 <li>SMARTY_PHP_PASSTHRU -> print tags as plain text</li>
 <li>SMARTY_PHP_QUOTE    -> escape tags as entities</li>
 <li>SMARTY_PHP_REMOVE   -> remove php tags</li>
 <li>SMARTY_PHP_ALLOW    -> execute php tags</li>
</ul>
`public` `$php_handling : int`
* Inherited from [\Smarty](classes/Smarty)

Array
#### plugins_dir

An array of directories searched for plugins.


`public` `$plugins_dir : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### recur_allowed_tpls

OWN BY BIKO
Templates that can be called recursive
used in function $this-&gt;_smarty_include


`public` `$recur_allowed_tpls`


#### recur_handler

OWN BY BIKO
Template that is called if a recursion was detected
used in function $this-&gt;_smarty_include


`public` `$recur_handler : string`

Array
#### request_use_auto_globals

Indicates wether $HTTP_*_VARS[] (request_use_auto_globals=false)
are uses as request-vars or $_*[]-vars. note: if
request_use_auto_globals is true, then $request_vars_order has
no effect, but the php-ini-value &quot;gpc_order&quot;


`public` `$request_use_auto_globals : bool`
* Inherited from [\Smarty](classes/Smarty)

Array
#### request_vars_order

The order in which request variables are registered, similar to
variables_order in php.ini E = Environment, G = GET, P = POST,
C = Cookies, S = Server


`public` `$request_vars_order : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### right_delimiter

The right delimiter used for the template tags.


`public` `$right_delimiter : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### secure_dir

This is the list of template directories that are considered secure. This
is used only if {@link $security} is enabled. One directory per array
element.  {@link $template_dir} is in this list implicitly.


`public` `$secure_dir : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### security

This enables template security. When enabled, many things are restricted
in the templates that normally would go unchecked. This is useful when
untrusted parties are editing templates and you want a reasonable level
of security. (no direct execution of PHP in templates for example)


`public` `$security : bool`
* Inherited from [\Smarty](classes/Smarty)

Array
#### security_settings

These are the security settings for Smarty. They are used only when
{@link $security} is enabled.


`public` `$security_settings : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### template_dir

The name of the directory where templates are located.


`public` `$template_dir : string`
* Inherited from [\Smarty](classes/Smarty)

Array
#### trusted_dir

This is an array of directories where trusted php scripts reside.

> $security is disabled during their inclusion/execution.
`public` `$trusted_dir : array`
* Inherited from [\Smarty](classes/Smarty)

Array
#### use_sub_dirs

This tells Smarty whether or not to use sub dirs in the cache/ and
templates_c/ directories. sub directories better organized, but
may not work well with PHP safe mode enabled.


`public` `$use_sub_dirs : bool`
* Inherited from [\Smarty](classes/Smarty)

Array


### Methods

#### __construct()

The class constructor.


* Inherited from [\Smarty](classes/Smarty)

`public` `__construct() : mixed`


#### _compile_resource()

compile the template


* Inherited from [\ZorgSmarty](classes/ZorgSmarty)

`public` `_compile_resource(string  $resource_name, string  $compile_path) : bool`


#### _compile_source()

compile the given source


* Inherited from [\Smarty](classes/Smarty)

`public` `_compile_source(string  $resource_name, string  $source_content, string  $compiled_content, mixed  $cache_include_path = null) : bool`


#### _dequote()

Remove starting and ending quotes from the string


* Inherited from [\Smarty](classes/Smarty)

`public` `_dequote(string  $string) : string`


#### _eval()

wrapper for eval() retaining $this


* Inherited from [\Smarty](classes/Smarty)

`public` `_eval(mixed  $code, mixed  $params = null) : mixed`


#### _fetch_resource_info()

fetch the template info. Gets timestamp, and source
if get_source is true

> sets $source_content to the source of the template, and
$resource_timestamp to its time stamp
* Inherited from [\Smarty](classes/Smarty)

`public` `_fetch_resource_info(mixed  $params) : bool`


#### _get_auto_filename()

get a concrete filename for automagically created content


* Inherited from [\Smarty](classes/Smarty)

`public` `_get_auto_filename(string  $auto_base, string  $auto_source = null, string  $auto_id = null) : string`


##### Tags
- **staticvar**: string|null
- **staticvar**: string|null
#### _get_auto_id()

returns an auto_id for auto-file-functions


* Inherited from [\Smarty](classes/Smarty)

`public` `_get_auto_id(string  $cache_id = null, string  $compile_id = null) : string|null`


#### _get_compile_path()

Get the compile path for this resource


* Inherited from [\Smarty](classes/Smarty)

`public` `_get_compile_path(string  $resource_name) : string`


#### _get_filter_name()

Extracts the filter name from the given callback


* Inherited from [\Smarty](classes/Smarty)

`public` `_get_filter_name(callable  $function) : string`


#### _get_plugin_filepath()

get filepath of requested plugin


* Inherited from [\Smarty](classes/Smarty)

`public` `_get_plugin_filepath(string  $type, string  $name) : string|bool`


#### _include()

wrapper for include() retaining $this


* Inherited from [\Smarty](classes/Smarty)

`public` `_include(mixed  $filename, mixed  $once = false, mixed  $params = null) : mixed`


#### _is_compiled()

test if resource needs compiling


* Inherited from [\Smarty](classes/Smarty)

`public` `_is_compiled(string  $resource_name, string  $compile_path) : bool`


#### _parse_resource_name()

parse out the type and name from the resource


* Inherited from [\Smarty](classes/Smarty)

`public` `_parse_resource_name(mixed  $params) : bool`


#### _process_compiled_include_callback()

callback function for preg_replace, to call a non-cacheable block


* Inherited from [\Smarty](classes/Smarty)

`public` `_process_compiled_include_callback(mixed  $match) : string`


#### _read_file()

read in a file


* Inherited from [\Smarty](classes/Smarty)

`public` `_read_file(string  $filename) : string`


#### _run_mod_handler()

Handle modifiers


* Inherited from [\Smarty](classes/Smarty)

`public` `_run_mod_handler() : string`


#### _smarty_cache_attrs()

get or set an array of cached attributes for function that is
not cacheable


* Inherited from [\Smarty](classes/Smarty)

`public` `_smarty_cache_attrs(mixed  $cache_serial, mixed  $count) : array`


#### _smarty_include()




* Inherited from [\Smarty](classes/Smarty)

`public` `_smarty_include(mixed  $params) : mixed`


#### _trigger_fatal_error()

trigger Smarty plugin error


* Inherited from [\Smarty](classes/Smarty)

`public` `_trigger_fatal_error(string  $error_msg, string  $tpl_file = null, int  $tpl_line = null, string  $file = null, int  $line = null, int  $error_type = E_USER_ERROR) : mixed`


#### _unlink()

unlink a file, possibly using expiration time


* Inherited from [\Smarty](classes/Smarty)

`public` `_unlink(string  $resource, int  $exp_time = null) : mixed`


#### append()

appends values to template variables


* Inherited from [\Smarty](classes/Smarty)

`public` `append(array|string  $tpl_var, mixed  $value = null, mixed  $merge = false) : mixed`


#### append_by_ref()

appends values to template variables by reference


* Inherited from [\Smarty](classes/Smarty)

`public` `append_by_ref(string  $tpl_var, mixed  $value, mixed  $merge = false) : mixed`


#### assign()

assigns values to template variables


* Inherited from [\Smarty](classes/Smarty)

`public` `assign(array|string  $tpl_var, mixed  $value = null) : mixed`


#### assign_by_ref()

assigns values to template variables by reference


* Inherited from [\Smarty](classes/Smarty)

`public` `assign_by_ref(string  $tpl_var, mixed  $value) : mixed`


#### clear_all_assign()

clear all the assigned template variables.


* Inherited from [\Smarty](classes/Smarty)

`public` `clear_all_assign() : mixed`


#### clear_all_cache()

clear the entire contents of cache (all templates)


* Inherited from [\Smarty](classes/Smarty)

`public` `clear_all_cache(string  $exp_time = null) : bool`


#### clear_assign()

clear the given assigned template variable.


* Inherited from [\Smarty](classes/Smarty)

`public` `clear_assign(string  $tpl_var) : mixed`


#### clear_cache()

clear cached content for the given template and cache id


* Inherited from [\Smarty](classes/Smarty)

`public` `clear_cache(string  $tpl_file = null, string  $cache_id = null, string  $compile_id = null, string  $exp_time = null) : bool`


#### clear_compiled_tpl()

clears compiled version of specified template resource,
or all compiled template files if one is not specified.

> This function is for advanced use only, not normally needed.
* Inherited from [\Smarty](classes/Smarty)

`public` `clear_compiled_tpl(string  $tpl_file = null, string  $compile_id = null, string  $exp_time = null) : bool`


#### clear_config()

clear configuration values


* Inherited from [\Smarty](classes/Smarty)

`public` `clear_config(string  $var = null) : mixed`


#### compile()

OWN BY BIKO **************************************************************************************
compile a template manualy.


* Inherited from [\ZorgSmarty](classes/ZorgSmarty)

`public` `compile(mixed  $template, mixed  $errors) : bool`


#### config_load()

load configuration values


* Inherited from [\Smarty](classes/Smarty)

`public` `config_load(string  $file, string  $section = null, string  $scope = &#039;global&#039;) : mixed`


#### display()

executes &amp; displays the template results


* Inherited from [\Smarty](classes/Smarty)

`public` `display(string  $resource_name, string  $cache_id = null, string  $compile_id = null) : mixed`


#### fetch()

executes &amp; returns or displays the template results


* Inherited from [\Smarty](classes/Smarty)

`public` `fetch(string  $resource_name, string  $cache_id = null, string  $compile_id = null, bool  $display = false) : mixed`


#### get_config_vars()

Returns an array containing config variables


* Inherited from [\Smarty](classes/Smarty)

`public` `get_config_vars(string  $name = null) : array`


#### get_registered_object()

return a reference to a registered object


* Inherited from [\Smarty](classes/Smarty)

`public` `get_registered_object(string  $name) : object`


#### get_template_vars()

Returns an array containing template variables


* Inherited from [\Smarty](classes/Smarty)

`public` `get_template_vars(string  $name = null) : array`


#### is_cached()

test to see if valid cache exists for this template


* Inherited from [\Smarty](classes/Smarty)

`public` `is_cached(string  $tpl_file, string  $cache_id = null, string  $compile_id = null) : string|bool`


#### load_filter()

load a filter of specified type and name


* Inherited from [\Smarty](classes/Smarty)

`public` `load_filter(string  $type, string  $name) : mixed`


#### register_block()

Registers block function to be used in templates


* Inherited from [\Smarty](classes/Smarty)

`public` `register_block(string  $block, string  $block_impl, mixed  $cacheable = true, mixed  $cache_attrs = null) : mixed`


#### register_compiler_function()

Registers compiler function


* Inherited from [\Smarty](classes/Smarty)

`public` `register_compiler_function(string  $function, string  $function_impl, mixed  $cacheable = true) : mixed`


#### register_function()

Registers custom function to be used in templates


* Inherited from [\Smarty](classes/Smarty)

`public` `register_function(string  $function, string  $function_impl, mixed  $cacheable = true, mixed  $cache_attrs = null) : mixed`


#### register_modifier()

Registers modifier to be used in templates


* Inherited from [\Smarty](classes/Smarty)

`public` `register_modifier(string  $modifier, string  $modifier_impl) : mixed`


#### register_object()

Registers object to be used in templates


* Inherited from [\Smarty](classes/Smarty)

`public` `register_object(string  $object, mixed  $object_impl, null|array  $allowed = array(), bool  $smarty_args = true, mixed  $block_methods = array()) : mixed`


#### register_outputfilter()

Registers an output filter function to apply
to a template output


* Inherited from [\Smarty](classes/Smarty)

`public` `register_outputfilter(callable  $function) : mixed`


#### register_postfilter()

Registers a postfilter function to apply
to a compiled template after compilation


* Inherited from [\Smarty](classes/Smarty)

`public` `register_postfilter(callable  $function) : mixed`


#### register_prefilter()

Registers a prefilter function to apply
to a template before compiling


* Inherited from [\Smarty](classes/Smarty)

`public` `register_prefilter(callable  $function) : mixed`


#### register_resource()

Registers a resource to fetch a template


* Inherited from [\Smarty](classes/Smarty)

`public` `register_resource(string  $type, array  $functions) : mixed`


#### template_exists()

Checks whether requested template exists.


* Inherited from [\Smarty](classes/Smarty)

`public` `template_exists(string  $tpl_file) : bool`


#### trigger_error()

trigger Smarty error


* Inherited from [\Smarty](classes/Smarty)

`public` `trigger_error(string  $error_msg, int  $error_type = E_USER_WARNING) : mixed`


#### unregister_block()

Unregisters block function


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_block(string  $block) : mixed`


#### unregister_compiler_function()

Unregisters compiler function


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_compiler_function(string  $function) : mixed`


#### unregister_function()

Unregisters custom function


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_function(string  $function) : mixed`


#### unregister_modifier()

Unregisters modifier


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_modifier(string  $modifier) : mixed`


#### unregister_object()

Unregisters object


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_object(string  $object) : mixed`


#### unregister_outputfilter()

Unregisters an outputfilter function


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_outputfilter(callable  $function) : mixed`


#### unregister_postfilter()

Unregisters a postfilter function


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_postfilter(callable  $function) : mixed`


#### unregister_prefilter()

Unregisters a prefilter function


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_prefilter(callable  $function) : mixed`


#### unregister_resource()

Unregisters a resource


* Inherited from [\Smarty](classes/Smarty)

`public` `unregister_resource(string  $type) : mixed`







***
[\\](Home) » Classes » ZorgSmarty