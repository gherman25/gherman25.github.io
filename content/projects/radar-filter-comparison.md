---
title: "IEKF vs. BRUF vs. Particle Filter for Range/Bearing/Doppler Radar Tracking"
date: 2026-07-26
ShowToc: false
hidemeta: true
---

**Status: in progress.** This page is a placeholder — full write-up and demo link will be added once the project is complete.

## Problem

A toy comparison of three nonlinear estimators — the Iterated Extended Kalman Filter (IEKF), the Bayesian Recursive Update Filter (BRUF), and a particle filter — on a simulated range/bearing/doppler radar tracking problem.

## Approach

- Simulate a target trajectory and radar measurements (range, bearing, doppler)
- Implement and tune each estimator on the same measurement model
- Compare tracking accuracy and estimator behavior across the three approaches
- Build a graphical interface to visualize tracks and filter performance

## Notes

This project has its own graphical interface and won't be embedded directly in this site. Once it's further along, this page will link out to the project's repo and demo.
