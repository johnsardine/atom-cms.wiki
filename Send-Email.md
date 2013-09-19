	core()->load->core('sendmail');
	$email = new SendMail();
	$email->SetFrom($from_email, utf8_decode($from_name));
	$email->AddAddress($to_email, utf8_decode($to_name));
	$email->Subject = $subject;
	$email->MsgHTML($email_body);
	$email->Send();