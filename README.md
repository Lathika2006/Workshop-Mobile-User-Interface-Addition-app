# Workshop-Mobile-User-Interface-Addition-app

# Addition of Two Numbers App

## Aim

To develop an Android application that performs the addition of two numbers.

---

# Algorithm

1. Start the application
2. Enter the first number
3. Enter the second number
4. Click the **ADD** button
5. Read both input numbers
6. Calculate the sum of the numbers
7. Display the result on the screen
8. Stop

---

# Code

## MainActivity.java

```java id="fdceqh"
package com.example.workshopadditionapp;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    Button btnAdd;
    TextView result;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        btnAdd = findViewById(R.id.btnAdd);
        result = findViewById(R.id.result);

        btnAdd.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                double n1 = Double.parseDouble(num1.getText().toString());
                double n2 = Double.parseDouble(num2.getText().toString());

                double sum = n1 + n2;

                result.setText("Result = " + sum);
            }
        });
    }
}
```

---

## activity_main.xml

```xml id="w5dw3g"
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter First Number"
        android:inputType="numberDecimal"/>

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Second Number"
        android:inputType="numberDecimal"
        android:layout_marginTop="10dp"/>

    <Button
        android:id="@+id/btnAdd"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="ADD"
        android:layout_marginTop="15dp"/>

    <TextView
        android:id="@+id/result"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Result"
        android:textSize="22sp"
        android:layout_marginTop="20dp"/>

</LinearLayout>
```


# Output Result

<img width="1362" height="722" alt="image" src="https://github.com/user-attachments/assets/3d357c85-38c2-4fc4-89b7-eb1d3d2f094f" />

<img width="1364" height="720" alt="image" src="https://github.com/user-attachments/assets/815951ac-ee6d-4273-bc0d-9678d24706bb" />


# Result

The Android application for addition of two numbers was developed successfully using Java and XML in Android Studio.
