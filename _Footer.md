`<?php
header('Content-type: application/json');
$clientId = '';
$clientSecretKey = '';
$timestamp = time();
$link = 'http://v.douyin.com/xYrtAo/';
$sign = md5($link . $timestamp . $clientSecretKey);
$postData = array('link' => $link, 'timestamp' => $timestamp, 'sign' => $sign, 'clientId' => $clientId);
$curl = curl_init('http://111.67.198.185/v1/video/prase.php');
curl_setopt($curl, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($curl, CURLOPT_POST, true);
curl_setopt($curl, CURLOPT_POSTFIELDS, http_build_query($postData));
$result = curl_exec($curl);
curl_close($curl);
print_r($result);`