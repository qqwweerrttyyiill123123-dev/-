<?php
ob_start();
$token = "00"; #8342719243:AAF4rXNKRXnWpdNIVX-ZAOdkNKaiiP6126M
define("API_KEY",$token);

echo file_get_contents("https://api.telegram.org/bot" . API_KEY . "/setwebhook?url=" . $_SERVER['SERVER_NAME'] . "" . $_SERVER['SCRIPT_NAME']);
function bot($method,$datas=[]){
$qqqqbqq = http_build_query($datas);
$url = "https://api.telegram.org/bot".API_KEY."/".$method."?$qqqqbqq";
$qqqqbqq = file_get_contents($url);
return json_decode($qqqqbqq);
} 
$sudo = 00; #61677884

$update = json_decode(file_get_contents('php://input'));
$message = $update->message;
$chat_id = $message->chat->id;
$text = $message->text;
$message_id = $update->callback_query->message->message_id;
$data = $update->callback_query->data;
$name = $up->from->first_name;
$update = json_decode(file_get_contents("php://input"));
$message = $update->message;
$reply_id              = $message->reply_to_message->from->id;
$type = $message->chat->type;

$name = $message->from->first_name;
if(isset($update->callback_query)){

$up = $update->callback_query;
$chat_id = $up->message->chat->id;
$from_id = $up->from->id;
$user = $up->from->username;
$name = $up->from->first_name;
$message_id = $up->message->message_id;
$data = $up->data;
}

$setting = json_decode(file_get_contents("setting.json"),true);
if (!file_exists("setting.json")) {
#	$put = [];
$setting["twasl"]["type"]="✅";
$setting["twasl"]["replymod"]="✅";

$setting["twasl"]["modetext1"]="✅";
$setting["twasl"]["modetext2"]="✅";
$setting["twasl"]["modetext3"]="✅";
$setting["twasl"]["modetext4"]="✅";
$setting["twasl"]["modetext5"]="✅";
$setting["twasl"]["modetext6"]="✅";
$setting["twasl"]["modetext7"]="✅";
$setting["twasl"]["modetext8"]="✅";
$setting["twasl"]["modetext9"]="✅";
$setting["twasl"]["modetext10"]="✅";
file_put_contents("setting.json", json_encode($setting));
}
$replymod=$setting["twasl"]["replymod"];
$typeing=$setting["twasl"]["type"];
