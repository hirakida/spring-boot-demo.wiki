
### Spring MVC
Spring MVCは「FrontControllerパターン」を採用している  

FrontControllerはDispatcherServletクラスとして実装されている  
クライアントからのリクエストをFrontControllerが受け取り、リクエストの内容に応じて実行するHandlerを選択する  

HandlerMappingが、クライアントからのリクエストをもとに、どのControllerを実行するかを決定する


