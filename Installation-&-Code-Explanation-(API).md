

## Necessary

`Authorization `
* Bluetooth
* Record

## Controls bluetooth connection

* **write(message)** is a function of setting up messages that are exchanged between a neckband and a mobile application. (

       /* Call this from the main activity to send data to the remote device */
            public void write(String message) {
                Log.d(TAG, "...Data to send: " + message + "...");
                byte[] msgBuffer = message.getBytes();
                try {
                    mmOutStream.write(msgBuffer);
                 } catch (IOException e) {
                        Log.d(TAG, "...Error data send: " + e.getMessage() + "...");
                    }
             }


* **handleMessage(msg)** is function that controls the operation of the neckband according to the incoming message. When the vibration on the `right comes, the message of a`, `b on the left`, and `c on the back` is sent. They also changed the screen color of the application according to each alphabet for visualization of the demo video.

            public void handleMessage(android.os.Message msg) {
                switch (msg.what) {
                    case RECEIVE_MESSAGE: //1인 경우
                        byte[] readBuf = (byte[]) msg.obj;
                        String strIncom = new String(readBuf, 0, msg.arg1); //들어오는 문자열
                        sb.append(strIncom);
                        int endOfLineIndex = sb.indexOf("\r\n"); //문자열 끝나는 곳 index
                        if (endOfLineIndex > 0) { //들어오는 문자열이 있다면
                            String sbprint = sb.substring(0, endOfLineIndex);
                            sb.delete(0, sb.length());
                            txtArduino.setText("Data from Arduino: " + sbprint);//결과적으로 sbprint가 아두이노에서 BTSerial.println(""); 해서 넘긴것
                            
                            if(sbprint.equals("a")){
                                rlayout.setBackgroundColor(Color.rgb(255, 0, 0));
                            }
                            else if(sbprint.equals("b")){
                                rlayout.setBackgroundColor(Color.rgb(0, 255, 0));
                            }
                            else if(sbprint.equals("c")){
                                rlayout.setBackgroundColor(Color.rgb(0, 0, 255));
                            }
                            btn1.setEnabled(true);
                            btn2.setEnabled(true);
                            btn3.setEnabled(true);
                            btn4.setEnabled(true);
                        }
                        break;
                }
            };
        };

## Setting option with function of Pronunciation Care

* **Function recognize()** can change the language of speech recognition. `LanguageType.KOREAN`, that is first parameter of `SpeechConfig`


        public void recognize() {
               try {
                    mRecognizer.recognize(new SpeechConfig(
                          LanguageType.KOREAN,
                          EndPointDetectType.AUTO));
               } catch (SpeechRecognitionException e) {
                    e.printStackTrace();
               }
        }


## Setting sensor value with neckband

* **Sensitivity to ambient noise** can be set. The default setting is set to `334`, living noise decibels. Lowering reduces sensitivity to noise, higher sensitivity increases.

      ``total -= readings[index];     
      readings[index] = abs(analogRead(A0)-334);       
      total += readings[index];     
      index++;       
      if (index >= NUMREADINGS)     
          index = 0;         
      average = abs(total / NUMREADINGS);

## Arduino

* **Normalization** 

       int sound = abs(analogRead(A0)-334);
       int sound2= abs(analogRead(A1)-334);
       int sound3= abs(analogRead(A2)-334);
 
       total -= readings[index];     
       readings[index] = abs(analogRead(A0)-334);     
       total += readings[index];     
       index++;       
       if (index >= NUMREADINGS)     
         index = 0;         
       average = abs(total / NUMREADINGS);

       total2 -= readings2[index2];     
       readings2[index2] = abs(analogRead(A1)-334);     
       total2 += readings2[index2];     
       index2++;       
       if (index2 >= NUMREADINGS)     
         index2 = 0;         
       average2 = abs(total2 / NUMREADINGS);

       total3 -= readings3[index3];     
       readings3[index3] = abs(analogRead(A2)-334);     
       total3 += readings3[index3];     
       index3++;       
       if (index3 >= NUMREADINGS)     
         index3 = 0;         
       average3 = abs(total3 / NUMREADINGS);