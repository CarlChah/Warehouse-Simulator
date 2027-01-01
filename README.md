# Warehouse Simulator

[![Tests](https://github.com/CarlChah/Warehouse-Simulator/actions/workflows/test.yml/badge.svg)](https://github.com/CarlChah/Warehouse-Simulator/actions/workflows/test.yml)

I built this for a warehouse that keeps missing its ship times and has to figure out what to do about it. Do you hire more people, change the way you pick, or spend the money on automation? This lets you test all of that on your own orders before you pay for any of it.

**[Try it here](https://gehirn.cc/warehouse-sim)**, there's nothing to install.

![A day running in the warehouse simulator](docs/simulator.jpg)

## How it works

1. **Set up your warehouse.** Upload your orders from Excel or CSV, or just use the sample data. Then set your doors, racks, crew and picking style. If you have an AutoCAD floor plan (saved as DXF), you can bring that in too.
2. **Watch the day run.** Trucks come in, pallets get put away, and orders get picked and loaded, all live in 3D. You'll see pretty quickly where things get stuck.
3. **Change something and run it again.** Try another picking style, better slotting, more people or robots. It always runs the same orders, so you know the difference comes from what you changed.
4. **See if it's worth it.** For each option you get what it costs to start, what it saves and how long it takes to pay back.

![The business case, with the options next to each other](docs/case.jpg)

## What the sample data shows

Picking smarter and moving products to better spots pays back in months. Robots take years. So for that warehouse, you'd fix how you work first and look at automation after.

## Good to know

The sample data is made up, so use it to compare options and don't read it as a quote. Some things are left out, like packing stations and damaged goods. Your files stay in your browser.

If you want to go deeper, [the details are here](docs/details.md): what your file needs, how the results compare to published warehouse numbers, and how the code is set up.
