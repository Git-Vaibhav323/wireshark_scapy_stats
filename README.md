# Wireshark Statistics Analysis Using CSV and Scapy

Analyze network traffic captured in Wireshark by exporting statistics to CSV and performing further analysis with **Python**, **Scapy**, **Pandas**, and **Matplotlib**. Understand protocol distribution, conversation patterns, packet timing, and traffic trends through code and visualizations.

---

## Objective

This project demonstrates how to:

- Export Wireshark statistics (Protocol Hierarchy, Conversations) as CSV
- Load and analyze those CSVs with Pandas
- Use Scapy to read `.pcap`/`.pcapng` captures for packet-level and timing analysis
- Visualize traffic (packets/sec, bytes/sec, TCP/UDP/HTTP-TLS) with Matplotlib

Useful for learning network communication patterns, packet distribution, and timing characteristics without leaving a Python/Colab environment.

---

## Requirements

- **Python 3** (tested on 3.12; works in Google Colab)
- **Scapy** – packet manipulation and reading pcap/pcapng
- **Matplotlib** – plots and graphs
- **Pandas** – reading and analyzing CSV exports from Wireshark

Install in Colab or locally:

```bash
pip install scapy matplotlib pandas
```

---

## Wireshark Exports Needed

Before running the notebook, export the following from Wireshark (after loading your capture):

| Export | Wireshark menu | Expected filename (or similar) |
|--------|----------------|---------------------------------|
| **Protocol Hierarchy** | Statistics → Protocol Hierarchy → Save as CSV | `protocolH.csv` |
| **Conversations** | Statistics → Conversations → (e.g. IPv4) → Save as CSV | `conversations.csv` |
| **Capture file** | File → Save As (or use existing) | `statss.pcapng` or any `.pcap`/`.pcapng` |

The notebook uses upload widgets in Colab to bring in these files; adjust filenames in the code if you use different names.

---

## What the Notebook Does

### 1. Setup and file upload

- Installs `scapy`, `matplotlib`, and `pandas`
- Uses Colab file upload to get:
  - `protocolH.csv`
  - `conversations.csv`
  - Your capture file (e.g. `statss.pcapng`)

### 2. Scapy-based traffic analysis (from PCAP)

- Reads the capture with `rdpcap()`
- Computes per-second aggregates:
  - Total packets per second
  - TCP packets per second
  - UDP packets per second
  - HTTP/HTTPS (TLS) packets per second
  - Bytes per second
- Plots each series with Matplotlib (time vs count/bytes)

### 3. Protocol Hierarchy CSV analysis

- Loads `protocolH.csv` with Pandas
- Derives:
  - Total packet count
  - Total data size (bytes)
  - Approximate header size (e.g. 20% of bytes)
- Helps interpret protocol distribution and overhead

### 4. Conversations CSV analysis

- Loads `conversations.csv` with Pandas
- Finds the address pair with **maximum bytes** exchanged
- Reports **packet counts** between each address pair
- Uses Scapy on the PCAP to compute **inter-packet timing** (average time between consecutive packets) per address pair

### 5. Conclusion

- Short summary of the workflow: Wireshark → CSV + PCAP → Python/Scapy/Pandas/Matplotlib for analysis and visualization.

---

## How to Run

### Google Colab (recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `wire_Stats.ipynb` or open it from this repo.
3. Run the first cells to install dependencies.
4. When prompted, upload:
   - Your Protocol Hierarchy CSV (e.g. `protocolH.csv`)
   - Your Conversations CSV (e.g. `conversations.csv`)
   - Your capture file (e.g. `statss.pcapng`).
5. Run the rest of the notebook in order.

### Local

1. Clone the repo and open the notebook in Jupyter or VS Code.
2. Install dependencies: `pip install scapy matplotlib pandas`
3. Place your CSV and pcap files in the same directory as the notebook (or change paths in the notebook).
4. Run all cells.

---

## Repository structure

```
wireshark_scapy_stats/
├── README.md           # This file
└── wire_Stats.ipynb    # Main Colab notebook
```

---

## License

Use and modify as needed for learning and experimentation.

---

## References

- [Wireshark](https://www.wireshark.org/) – network protocol analyzer
- [Scapy](https://scapy.net/) – Python packet manipulation and capture reading
- [Pandas](https://pandas.pydata.org/) – data analysis
- [Matplotlib](https://matplotlib.org/) – plotting
