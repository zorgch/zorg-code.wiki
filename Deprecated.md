**Navigation**
* [www/includes/anficker.inc.php](#wwwincludesanfickerincphp)
* [www/includes/forum.inc.php](#wwwincludesforumincphp)
* [www/includes/gallery.inc.php](#wwwincludesgalleryincphp)
* [www/includes/imap.inc.php](#wwwincludesimapincphp)
* [www/includes/schach.inc.php](#wwwincludesschachincphp)
* [www/includes/smarty.inc.php](#wwwincludessmartyincphp)
* [www/includes/usersystem.inc.php](#wwwincludesusersystemincphp)
* [www/includes/util.inc.php](#wwwincludesutilincphp)
* [www/mobilezorg/index.php](#wwwmobilezorgindexphp)

## [www/includes/anficker.inc.php](file-anficker.inc.php)

1 Deprecated elements
- \Anficker::addRandomAnfick2Log() (line 239): 
## [www/includes/forum.inc.php](file-forum.inc.php)

1 Deprecated elements
- \Comment::getHTMLadditional() (line 316): see smartyresource_comments_get_childposts()??? (26.10.2018)
- \Forum::getFormBoardsShown() (line 1076): Merged with and replaced by Forum::getForumBoards()
- \Forum::getFormNewPart1of2() (line 1194): 
- \Thread::printChildPosts() (line 2638): see smartyresource_comments_get_childposts??? (26.10.2018)
## [www/includes/gallery.inc.php](file-gallery.inc.php)

1 Deprecated elements
- \extension() (line 1304): Use pathinfo($file, PATHINFO_EXTENSION);
- \imgName() (line 1368): replace all references to this function with new picHasTitle()
## [www/includes/imap.inc.php](file-imap.inc.php)

1 Deprecated elements
- \imap (line 12): IMAP wird nicht mehr genutzt
- \ImapStatic::getMailStatus() (line 182): 
## [www/includes/schach.inc.php](file-schach.inc.php)

1 Deprecated elements
- \setStartingplayer() (line 130): In der DB gibt es kein Table "game", nur "chess_game_OLD" (IneX, 18.04.2020)
- \buildTitle() (line 154): In der DB gibt es kein Table "chess_game", nur "chess_game_OLD" (IneX, 18.04.2020)
- \getMyFigureColor() (line 201): In der DB gibt es kein Table "chess_game", nur "chess_game_OLD" (IneX, 18.04.2020)
- \doMove() (line 310): In der DB gibt es kein Table "chess_board", nur "chess_board_old" (IneX, 18.04.2020)
- \getFigure() (line 357): In der DB gibt es kein Table "chess_board", nur "chess_board_old" (IneX, 18.04.2020)
- \isFieldTaken() (line 502): In der DB gibt es kein Table "chess_board", nur "chess_board_old" / IneX, 18.04.2020
- \isPlayerOnField() (line 520): In der DB gibt es kein Table "chess_board", nur "chess_board_old"
- \isRookOnField() (line 558): In der DB gibt es kein Table "chess_board", nur "chess_board_old" / IneX, 18.04.2020
- \hasBeenMoved() (line 584): In der DB gibt es kein Table "chess_board", nur "chess_board_old" / IneX, 18.04.2020
- \writeHistory() (line 614): In der DB gibt es kein Table "history", nur "chess_history" & "chess_history_old" / IneX, 18.04.2020
- \writeMoveToDB() (line 663): In der DB gibt es kein Table "chess_board", nur "chess_board_OLD" / IneX, 18.04.2020
## [www/includes/smarty.inc.php](file-smarty.inc.php)

1 Deprecated elements
- \package_path() (line 515): Obsolet seit Packages neu in der DB via tpl_packages abgefragt und eingebunden werden
## [www/includes/usersystem.inc.php](file-usersystem.inc.php)

1 Deprecated elements
- \usersystem::getFormFieldUserlist() (line 1023): 
- \usersystem::userpic() (line 1191): 
- \usersystem::id2mailuser() (line 1434): 
- \usersystem::link_userpage() (line 1494): Ersetzt mit usersystem::userprofile_link()
- \usersystem::userpagelink() (line 1522): Ersetzt mit usersystem::userprofile_link()
## [www/includes/util.inc.php](file-util.inc.php)

1 Deprecated elements
- \emailusername() (line 182): 
- \isMobileClient() (line 785): 
## [www/mobilezorg/index.php](file-index.php)

1 Deprecated elements
- \unreadMessages() (line 248): 

***
[\\](Home) » Deprecated elements