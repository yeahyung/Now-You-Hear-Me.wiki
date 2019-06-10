## Controls bluetooth connection

* **write(message)** is a function of setting up messages that are exchanged between a neckband and a mobile application.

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

