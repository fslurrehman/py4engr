# Your first engineering GUI

A useful program is not just a calculation: it is also an interface that another person can understand and use without editing the source code. In this chapter, build the same small engineering current calculator in five environments, then adapt it to a new engineering problem.

**Open the lesson:** [Your First Engineering GUI — Google Colab](https://colab.research.google.com/drive/1pSvWqHcR-a1x8MncNRDRTSq6oaEsKFi9?usp=sharing)

Save a personal copy in Drive before editing the shared notebook. A standard Python 3 CPU runtime is sufficient for the Colab exercises. Run cells from the top with Shift + Enter, or use Runtime → Run all. The notebook includes an optional companion spreadsheet; all essential exercises and checks work independently in Colab.

## 1 · The calculation and the interface

Suppose a lab partner wants to calculate the current through an ideal resistor using a measured voltage and resistance. Ohm's law gives I = V/R in amperes. To display current in milliamperes (mA), multiply by 1000:

**I (mA) = 1000 × V (V) / R (Ω)**

For a voltage of 5 V and resistance of 1000 Ω, I = 5.00 mA. If the resistance doubles to 2000 Ω while the voltage stays the same, the current halves to 2.50 mA.

A GUI (graphical user interface) separates the calculation from the interface. The calculator has two input fields, a Calculate button and a result label. Each field has visible units. The equation is unchanged across all the interfaces.

| Concept | What it means |
|---|---|
| Widget | A screen control, such as a text box, button or label |
| Layout | The arrangement and spacing of controls |
| Event | Something the user does, such as a click, keypress or tap |
| Callback | A function registered to run when the event occurs |
| State | The current values the interface remembers |
| Validation | Checking inputs before using them in the equation |

## 2 · Build a calculator in Colab with ipywidgets

In Section 1, the notebook first defines `current_reading(voltage, resistance)`, a reusable Python function. Convert text with `float`, handle conversion errors, check that numbers are finite, allow zero volts, and require resistance strictly above zero. Only then calculate and format the answer. The original function also rejects an excessively large, nonfinite result.

```python
print(current_reading(5, 1000))  # 5.00 mA
print(current_reading(5, 2000))  # 2.50 mA
```

Next, run the widget cell. `ui.Text` creates the input fields, `ui.Button` creates the button, `ui.Label` displays the result, and `ui.VBox` stacks the controls vertically. The click registration is the key connection:

```python
def calculate(clicked_button):
    reading = current_reading(volts.value, ohms.value)
    answer.value = reading

button.on_click(calculate)
```

Use the function name `calculate` without parentheses when registering it. A function call with parentheses would execute at setup rather than wait for the click. The widget library handles the event loop; `observe` clears the outdated result when either input changes.

**Try it:** Enter 9 V and 330 Ω; predict the result, then click Calculate. It should give 27.27 mA. Erase the voltage, enter 0 V, and compare the two outcomes. A missing value is not a real zero. Try a zero resistance too. If interactive widgets are unavailable, use the form cell or call `current_reading` directly.

Run the folder setup cell before proceeding. The `gui_lab` directory is created in the temporary Colab session. Four `%%writefile` cells save standalone examples rather than trying to run a desktop window in Colab.

## 3 · Tkinter: a simple desktop engineering tool

Tkinter is useful for small offline Python calculators and unit converters. The example stacks labels, entries and a button with `pack()`. `command=calculate` registers the callback, and `window.mainloop()` waits for events and keeps the window responsive.

![Actual Tkinter calculator window supplied in the notebook, showing 5.00 mA](engineering-gui/tkinter-current.png)

**Run it locally:** Run the notebook's Tkinter file cell and download `gui_lab/tk_current.py` from the Colab Files pane. A local desktop display and a Python installation with Tk are required. Test and run from the terminal in the downloaded file's directory:

| System | Test Tk | Run the program |
|---|---|---|
| Windows | `py -m tkinter` | `py tk_current.py` |
| macOS / Linux | `python3 -m tkinter` | `python3 tk_current.py` |

Close the test window before running the calculator. If an input field is invisible, check whether its `.pack()` call is missing. Experiment by increasing the button's vertical padding: the layout changes, but the result should still be 5.00 mA for the original values.

## 4 · PyQt6: a more structured desktop form

PyQt6 uses Qt widgets. `QFormLayout` places labels beside input fields, `QLineEdit` collects text, `QPushButton` creates the button, and `QLabel` displays results. A clicked button emits a **signal**. The connected callback is the **slot** that responds.

![Actual PyQt6 calculator form supplied in the notebook](engineering-gui/pyqt6-current.png)

Run the PyQt6 file cell, download `qt_current.py`, and use the notebook's operating-system-specific instructions to create a Python virtual environment and install PyQt6. For a Linux or macOS terminal:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6
python qt_current.py
```

The notebook also gives the Windows commands. Keep applications separate from the Colab runtime: a desktop application needs a desktop window. In this example `button.clicked.connect(calculate)` connects the event; `app.exec()` keeps the application running.

**Experiment:** Comment out the signal connection temporarily, restart, and click the button. The interface exists but the result no longer updates. Restore the line and add an input placeholder such as `Example 1000`. Explain why the placeholder is not a valid numeric input.

## 5 · Web app: HTML, CSS and JavaScript

The same calculator can be delivered as a browser page, without a Python desktop installation or web server. Run the `current.html` file cell, then the preview cell. The preview uses a sandboxed iframe; if it is blocked, download the HTML file and open it in your browser.

| Technology | Responsibility | In the supplied example |
|---|---|---|
| HTML | Structure and accessibility | Labels, numeric input fields, button and output |
| CSS | Appearance and layout | Grid layout, spacing, colour and readable controls |
| JavaScript | Behaviour and calculation | Read values, validate, calculate, update output |

The web form listens for `submit`, so both clicking Calculate and pressing Enter can work. `event.preventDefault()` avoids reloading the page. `valueAsNumber` returns a numeric value, or NaN for a missing/invalid numeric input. The JavaScript uses `Number.isFinite`, calculates mA and formats the result with `toFixed(2)`.

![Web calculator generated from the notebook's HTML example](engineering-gui/web-current.png)

Try 9 V and 330 Ω, then change the display to three decimal places with `toFixed(3)`. The expected display becomes 27.273 mA. Changing display precision does not change Ohm's law. Restore two decimal places for the test lab.

## 6 · Mobile app: React Native and Expo Snack

A phone interface is useful when measurements are taken away from a desk. React Native describes a screen using JavaScript and JSX components such as `View`, `TextInput`, `Text` and `Button`.

Run the `App.js` file cell. Open [Expo Snack](https://snack.expo.dev/), replace the starter `App.js` with the code from the notebook (without the `%%writefile` line), and choose Android, iOS or Web preview. This is a preview exercise, not an app-store release.

`useState` stores the current voltage, resistance and result. `onChangeText` updates an input's state; `onPress={calculate}` connects the button; `setResult` updates the displayed result. A special check rejects a blank voltage before numeric conversion, because JavaScript can otherwise convert an empty string to zero. After changing an input, tap Calculate again for a fresh result.

**Try it:** Enter 5 V and 1000 Ω, then tap Calculate. Try a blank and a real zero separately. Change the spacing between controls and check that the units remain readable and the button remains reachable even with the phone keyboard open.

## 7 · Compare the interfaces and test the program

| Interface | Where it runs | How the action is connected |
|---|---|---|
| ipywidgets | Colab | `button.on_click(calculate)` |
| Tkinter | Local Python desktop | `command=calculate` |
| PyQt6 | Local Python desktop | `button.clicked.connect(calculate)` |
| Web HTML/CSS/JS | Browser | `form.addEventListener('submit', calculate)` |
| React Native | Expo Snack preview | `onPress={calculate}` |

The formula is the same; only the way a person enters values and triggers a calculation changes. Choose the environment according to the users and their devices.

Test your chosen interface manually and use the notebook's independent checker. Compare these reference values:

| Voltage (V) | Resistance (Ω) | Current (mA) |
|---:|---:|---:|
| 5 | 1000 | 5.00 |
| 9 | 330 | 27.27 |
| 0 | 330 | 0.00 |
| 3.3 | 220 | 15.00 |
| 5 | 2000 | 2.50 |

Also try nonnumeric text, blank input, negative voltage and zero resistance. Recover by returning to valid inputs. A program that produces the right number but ignores the button or displays an outdated answer is not a successful GUI. The notebook's automatic nine-case checker tests the initial Python function, not every button in every interface. Test each GUI individually. As an extension, add an explicit finite-result check to the basic desktop versions too.

## 8 · Mini-project: a lab cart speed calculator

A cart travels 12 m in 4 s. Use the same interface pattern to compute average speed in m/s: distance divided by time. Try writing the function in the notebook before opening the worked solution at the end.

1. Make the two inputs Distance (m) and Time (s), and rename the button Calculate speed.
2. Read and validate each input. Allow zero distance and require time greater than zero; reject blanks and nonnumeric entries.
3. Call the speed function and format the result to two decimals in m/s. Do not multiply by 1000: unlike the current calculator, these input units already agree with the result.
4. Predict and check 12 m in 4 s, 0 m in 2 s, and 12 m in 0 s. The first is 3.00 m/s; the second is 0.00 m/s; the third should show a correction rather than divide by zero.
5. Ask a partner to test the screen and explain the difference between an invalid input and a valid zero.

## 9 · Save your work

The notebook's final ZIP cell bundles `tk_current.py`, `qt_current.py`, `current.html` and `App.js` into **gui_examples.zip**. Run the folder setup and all four file-writing cells first. In Colab, refresh Files and download the ZIP before the session ends. Extract it on your computer before running the desktop or web files. Keep your modified notebook, a screenshot of a successful result, and a short test record.

**Reflect:** If you were designing a field tool for civil engineers, would you choose a desktop window, a browser form or a mobile interface? Give one reason related to the person using it and one related to the device. Then choose another engineering equation (such as unit conversion, quantity estimation or average speed) and build your own interface using the same validation and event pattern.
