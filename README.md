<h1 align="center">Mixed-Signal Impedance Analyser with Auto-Ranging AFE</h1>

<p align="center">
  Electronic Design Laboratory (EE344), IIT Bombay, Spring 2026
</p>

<p align="center">
  <img src="Device-look/south-east.jpeg" alt="The finished impedance analyser" width="80%">
</p>

<p align="center">
  <b>1 kHz to 100 kHz</b> &nbsp;|&nbsp; <b>AD5933</b> &nbsp;|&nbsp; <b>Auto ranging AFE</b> &nbsp;|&nbsp; <b>2 layer PCB</b> &nbsp;|&nbsp; <b>Raspberry Pi Pico</b>
</p>

<p align="center">
  <a href="schem.pdf"><b>Schematic (PDF)</b></a> &nbsp;|&nbsp;
  <a href="design.kicad_pcb"><b>PCB layout (KiCad)</b></a> &nbsp;|&nbsp;
  <a href="Simulation"><b>Simulations</b></a>
</p>

## Overview

This is a bench impedance analyser that sweeps a component from 1 kHz to 100 kHz and measures its impedance at each step. We designed the analog front end and the board in KiCad, then built and wired it into a working unit.

An AD5933 generates the excitation and measures the response. The front end uses ADA4851 op amps, and an ADG1604 multiplexer switches between feedback resistors so that the gain suits the impedance being measured. A Raspberry Pi Pico runs the sweep, the calibration and the data acquisition.

<p align="center">
  <img src="Device-look/top.jpeg" alt="Top view of the device" height="280">
  <img src="Device-look/rear.jpeg" alt="Rear view of the device" height="280">
</p>

<p align="center">
  <em>Top and rear views</em>
</p>

## Schematic

<p align="center">
  <a href="schem.pdf"><img src="schem_page-0001.jpg" alt="Schematic of the impedance analyser" width="100%"></a>
</p>

<p align="center">
  <em>Click the schematic to open the PDF</em>
</p>

## Board layout

<p align="center">
  <img src="PCB-Pictures/layer_all.jpeg" alt="All PCB layers" width="75%">
</p>

<p align="center">
  <img src="PCB-Pictures/layer1.jpeg" alt="PCB layer 1" height="260">
  <img src="PCB-Pictures/layer2.jpeg" alt="PCB layer 2" height="260">
</p>

<p align="center">
  <em>Both layers together, then layer 1 and layer 2</em>
</p>

## From layout to board

<p align="center">
  <img src="PCB-Pictures/frontview.jpeg" alt="Front view of the design" height="260">
  <img src="PCB-Pictures/printed_front.jpeg" alt="Front of the printed board" height="260">
</p>

<p align="center">
  <em>Front: design and printed board</em>
</p>

<p align="center">
  <img src="PCB-Pictures/backview.jpeg" alt="Back view of the design" height="260">
  <img src="PCB-Pictures/printed_back.jpeg" alt="Back of the printed board" height="260">
</p>

<p align="center">
  <em>Back: design and printed board</em>
</p>

## Wiring and assembly

<p align="center">
  <img src="Wired/1.jpeg" alt="Wiring, photo 1" height="230">
  <img src="Wired/2.jpeg" alt="Wiring, photo 2" height="230">
  <img src="Wired/3.jpeg" alt="Wiring, photo 3" height="230">
  <img src="Wired/4.jpeg" alt="Wiring, photo 4" height="230">
  <img src="Wired/5.jpeg" alt="Wiring, photo 5" height="230">
  <img src="Wired/6.jpeg" alt="Wiring, photo 6" height="230">
  <img src="Wired/7.jpeg" alt="Wiring, photo 7" height="230">
</p>

## Files

* [`schem.pdf`](schem.pdf): schematic
* [`schematic.kicad_sch`](schematic.kicad_sch): schematic source
* [`design.kicad_pcb`](design.kicad_pcb): PCB layout source
* [`Simulation`](Simulation): circuit simulations

## Team
* Aditya Jungade
* Arnav Bhate
* B Yaswanth Ram Kumar
* Darsh Prakash Patel
* Meet Agrawal

Guide: Prof. Siddharth Tallur, Department of Electrical Engineering, IIT Bombay
