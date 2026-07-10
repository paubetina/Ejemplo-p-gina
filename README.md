import React from 'react';
import { Layout, Calendar, MapPin, Building2, AlertTriangle, CheckCircle, Clock } from 'lucide-react';

export default function PackoutDashboard() {
  // Datos simulados extraídos de la captura
  const data = {
    business: "Hiya Health",
    site: "Denver",
    dateRange: "10/07/2026 - 10/07/2026",
    metrics: {
      totalOpenCartons: 1377,
      scannedCartons: 1372,
      leftToScan: 5,
      estCartonsPerHour: 5068,
      scannedLastHour: 1267,
      todayAvgPerHour: 228.7,
      estCompletionTime: "10:54",
      estCompletionDate: "Jul 10, 2026"
    }
  };

  return (
    <div className="min-h-screen bg-[#F7F7F7] font-sans text-[#032539] p-6 antialiased">
      
      {/* HEADER / TOP BAR */}
      <header className="max-w-7xl mx-auto mb-8 flex flex-col md:flex-row md:items-center md:justify-between gap-4 border-b border-gray-200 pb-5">
        <div>
          <h1 className="text-2xl font-bold tracking-wide uppercase text-[#032539]">
            Packout Efficiencies
          </h1>
          <p className="text-xs text-gray-500 mt-1">Operational Performance & Tracking</p>
        </div>

        {/* FILTERS - Clean, independent components without dark heavy background */}
        <div className="flex flex-wrap items-center gap-4">
          {/* Business Filter */}
          <div className="flex items-center bg-white border border-gray-200 rounded-lg px-3 py-1.5 shadow-sm">
            <Building2 className="w-4 h-4 text-[#1C768F] mr-2" />
            <div className="text-left">
              <span className="block text-[10px] uppercase font-semibold text-gray-400">Business</span>
              <span className="text-sm font-medium text-[#032539]">{data.business}</span>
            </div>
          </div>

          {/* Site Filter */}
          <div className="flex items-center bg-white border border-gray-200 rounded-lg px-3 py-1.5 shadow-sm">
            <MapPin className="w-4 h-4 text-[#1C768F] mr-2" />
            <div className="text-left">
              <span className="block text-[10px] uppercase font-semibold text-gray-400">Site</span>
              <span className="text-sm font-medium text-[#032539]">{data.site}</span>
            </div>
          </div>

          {/* Date Filter */}
          <div className="flex items-center bg-white border border-gray-200 rounded-lg px-3 py-1.5 shadow-sm">
            <Calendar className="w-4 h-4 text-[#1C768F] mr-2" />
            <div className="text-left">
              <span className="block text-[10px] uppercase font-semibold text-gray-400">Packing Date</span>
              <span className="text-sm font-medium text-[#032539]">{data.dateRange}</span>
            </div>
          </div>
        </div>
      </header>

      {/* DASHBOARD GRID */}
      <main className="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-4 gap-4">
        
        {/* LEFT & CENTER BLOCKS (Standard Cards) */}
        <div className="lg:col-span-3 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
          
          {/* Total Open Cartons */}
          <div className="bg-white border border-gray-200 rounded-lg p-5 shadow-sm flex flex-col justify-between min-h-[140px]">
            <span className="text-xs font-medium text-gray-500 uppercase tracking-wider">Total Open Cartons</span>
            <span className="text-3xl font-bold text-[#032539] my-2">
              {data.metrics.totalOpenCartons.toLocaleString()}
            </span>
            <span className="text-[11px] text-gray-400">Base total index</span>
          </div>

          {/* Total Scanned Cartons */}
          <div className="bg-white border border-gray-200 rounded-lg p-5 shadow-sm flex flex-col justify-between min-h-[140px]">
            <span className="text-xs font-medium text-gray-500 uppercase tracking-wider">Scanned Cartons</span>
            <div className="flex items-baseline gap-2 my-2">
              <span className="text-3xl font-bold text-[#1C768F]">
                {data.metrics.scannedCartons.toLocaleString()}
              </span>
              <CheckCircle className="w-4 h-4 text-[#1C768F] self-center" />
            </div>
            <span className="text-[11px] text-gray-400">Processed successfully</span>
          </div>

          {/* Left to Scan - Dynamic Warning Color */}
          <div className={`bg-white border rounded-lg p-5 shadow-sm flex flex-col justify-between min-h-[140px] transition-colors ${data.metrics.leftToScan > 0 ? 'border-red-100 bg-red-50/10' : 'border-gray-200'}`}>
            <span className="text-xs font-medium text-gray-500 uppercase tracking-wider">Left to Scan</span>
            <div className="flex items-baseline gap-2 my-2">
              <span className={`text-3xl font-bold ${data.metrics.leftToScan > 0 ? 'text-[#EF476F]' : 'text-[#032539]'}`}>
                {data.metrics.leftToScan}
              </span>
              {data.metrics.leftToScan > 0 && <AlertTriangle className="w-4 h-4 text-[#EF476F] self-center" />}
            </div>
            <span className="text-[11px] text-gray-400">Pending operational queue</span>
          </div>

          {/* Estimated Cartons Per Hour */}
          <div className="bg-white border border-gray-200 rounded-lg p-5 shadow-sm flex flex-col justify-between min-h-[140px]">
            <span className="text-xs font-medium text-gray-500 uppercase tracking-wider">Est. Cartons / Hour</span>
            <span className="text-3xl font-bold text-[#032539] my-2">
              {data.metrics.estCartonsPerHour.toLocaleString()}
            </span>
            <span className="text-[11px] text-gray-400">Current velocity projection</span>
          </div>

          {/* Cartons Scanned Last Hour */}
          <div className="bg-white border border-gray-200 rounded-lg p-5 shadow-sm flex flex-col justify-between min-h-[140px]">
            <span className="text-xs font-medium text-gray-500 uppercase tracking-wider">Scanned (Last Hour)</span>
            <span className="text-3xl font-bold text-[#EB8B46] my-2">
              {data.metrics.scannedLastHour.toLocaleString()}
            </span>
            <span className="text-[11px] text-gray-400">Real-time performance</span>
          </div>

          {/* Today's AVG Cartons Per Hour */}
          <div className="bg-white border border-gray-200 rounded-lg p-5 shadow-sm flex flex-col justify-between min-h-[140px]">
            <span className="text-xs font-medium text-gray-500 uppercase tracking-wider">Today's AVG / Hour</span>
            <span className="text-3xl font-bold text-[#032539] my-2">
              {data.metrics.todayAvgPerHour}
            </span>
            <span className="text-[11px] text-gray-400">Historical shift average</span>
          </div>

        </div>

        {/* RIGHT BLOCK (Asymmetric Double-Height Card) */}
        <div className="lg:col-span-1">
          <div className="bg-white border-2 border-[#1C768F] rounded-lg p-6 shadow-md h-full flex flex-col justify-between min-h-[300px] relative overflow-hidden">
            {/* Subtle decorative background accent */}
            <div className="absolute top-0 right-0 w-24 h-24 bg-[#1C768F]/5 rounded-bl-full pointer-events-none" />
            
            <div>
              <div className="flex items-center gap-2 mb-1">
                <Clock className="w-4 h-4 text-[#1C768F]" />
                <span className="text-xs font-bold text-[#1C768F] uppercase tracking-wider">
                  Est. Completion Time
                </span>
              </div>
              <p className="text-[11px] text-gray-400">Based on active packing velocity</p>
            </div>

            <div className="my-auto py-6">
              <span className="block text-5xl font-black text-[#032539] tracking-tight">
                {data.metrics.estCompletionTime}
              </span>
              <span className="inline-block mt-2 px-2.5 py-0.5 bg-[#F7F7F7] text-[#032539] rounded text-xs font-medium border border-gray-100">
                {data.metrics.estCompletionDate}
              </span>
            </div>

            <div className="border-t border-gray-100 pt-3">
              <div className="w-full bg-gray-100 h-1.5 rounded-full overflow-hidden">
                <div 
                  className="bg-[#1C768F] h-1.5 rounded-full" 
                  style={{ width: `${(data.metrics.scannedCartons / data.metrics.totalOpenCartons) * 100}%` }}
                />
              </div>
              <div className="flex justify-between text-[10px] text-gray-400 mt-1.5">
                <span>Progress</span>
                <span className="font-medium text-gray-600">
                  {((data.metrics.scannedCartons / data.metrics.totalOpenCartons) * 100).toFixed(1)}%
                </span>
              </div>
            </div>
          </div>
        </div>

      </main>
    </div>
  );
}
