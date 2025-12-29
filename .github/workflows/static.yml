import React, { useState, useEffect } from 'react';
import { RadarChart, PolarGrid, PolarAngleAxis, PolarRadiusAxis, Radar, ResponsiveContainer, BarChart, Bar, XAxis, YAxis, Tooltip, Legend } from 'recharts';
import { Save, Calendar, TrendingUp, Award } from 'lucide-react';

const IFSJTracker = () => {
  const [currentSection, setCurrentSection] = useState(0);
  const [data, setData] = useState({});
  const [showResults, setShowResults] = useState(false);
  const [history, setHistory] = useState([]);

  useEffect(() => {
    loadHistory();
  }, []);

  const loadHistory = async () => {
    try {
      const keys = await window.storage.list('ifsj:');
      if (keys && keys.keys) {
        const entries = await Promise.all(
          keys.keys.map(async (key) => {
            const result = await window.storage.get(key);
            return result ? JSON.parse(result.value) : null;
          })
        );
        setHistory(entries.filter(e => e).sort((a, b) => new Date(b.date) - new Date(a.date)));
      }
    } catch (error) {
      console.log('Pas d\'historique disponible');
    }
  };

  const sections = [
    {
      name: 'Physique',
      key: 'P',
      fields: [
        { name: 'H_c', label: 'Heure de coucher (0-24)', type: 'number', min: 0, max: 24, step: 0.5 },
        { name: 'N_h', label: 'Heures de sommeil', type: 'number', min: 0, max: 24, step: 0.5 },
        { name: 'E', label: 'Sport type E (Endurance)', type: 'boolean' },
        { name: 'N', label: 'Sport type N (Natation)', type: 'boolean' },
        { name: 'J', label: 'Sport type J (Jeu)', type: 'boolean' },
        { name: 'PD', label: 'Petit déjeuner', type: 'boolean' },
        { name: 'Dj', label: 'Déjeuner', type: 'boolean' },
        { name: 'Dn', label: 'Dîner', type: 'boolean' },
        { name: 'P_h', label: 'Hygiène & santé (0-10)', type: 'number', min: 0, max: 10, step: 0.5 }
      ]
    },
    {
      name: 'Mental',
      key: 'M',
      fields: [
        { name: 'Nl', label: 'Nouvelles leçons théoriques', type: 'number', min: 0 },
        { name: 'Cp', label: 'Nouvelles compétences pratiques', type: 'number', min: 0 },
        { name: 'Ps', label: 'Problèmes simples résolus', type: 'number', min: 0 },
        { name: 'Pd', label: 'Problèmes difficiles résolus', type: 'number', min: 0 },
        { name: 'Nt', label: 'Nouveaux trucs appris', type: 'number', min: 0 },
        { name: 'pages', label: 'Pages lues', type: 'number', min: 0 },
        { name: 'R_test', label: 'Score raisonnement (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'ideas', label: 'Nouvelles idées mentales', type: 'number', min: 0 }
      ]
    },
    {
      name: 'Éthique',
      key: 'E',
      fields: [
        { name: 'nb_altruistes', label: 'Actions altruistes', type: 'number', min: 0 },
        { name: 'nb_foolish', label: 'Actes inconscients', type: 'number', min: 0 },
        { name: 'E_d', label: 'Discipline personnelle (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'E_j', label: 'Justice & honnêteté (0-10)', type: 'number', min: 0, max: 10, step: 0.5 }
      ]
    },
    {
      name: 'Émotionnel',
      key: 'Em',
      fields: [
        { name: 'Em_s', label: 'Sérénité / stress (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'Em_g', label: 'Gratitude (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'Em_c', label: 'Maîtrise émotionnelle (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'Em_e', label: 'Équilibre de l\'humeur (0-10)', type: 'number', min: 0, max: 10, step: 0.5 }
      ]
    },
    {
      name: 'Social',
      key: 'S',
      fields: [
        { name: 'S_r', label: 'Qualité des relations (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'conv', label: 'Conversations significatives', type: 'number', min: 0 },
        { name: 'qual_comm', label: 'Qualité communication (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'good', label: 'Actions sociales positives', type: 'number', min: 0 },
        { name: 'bad', label: 'Actions sociales négatives', type: 'number', min: 0 },
        { name: 'S_c', label: 'Coopération / entraide (0-10)', type: 'number', min: 0, max: 10, step: 0.5 }
      ]
    },
    {
      name: 'Créativité',
      key: 'C',
      fields: [
        { name: 'ideas_n', label: 'Nouvelles idées', type: 'number', min: 0 },
        { name: 'ideas_q', label: 'Qualité des idées (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'proj_n', label: 'Projets créatifs', type: 'number', min: 0 },
        { name: 'proj_q', label: 'Créativité des projets (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'C_r', label: 'Résolution créative (0-10)', type: 'number', min: 0, max: 10, step: 0.5 }
      ]
    },
    {
      name: 'Futur / Planification',
      key: 'F',
      fields: [
        { name: 'obj_q', label: 'Qualité des objectifs (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'precision', label: 'Objectifs clairement définis', type: 'boolean' },
        { name: 'done', label: 'Deadlines respectées', type: 'number', min: 0 },
        { name: 'total', label: 'Deadlines totales', type: 'number', min: 0 },
        { name: 'F_s', label: 'Vision long terme (0-10)', type: 'number', min: 0, max: 10, step: 0.5 }
      ]
    },
    {
      name: 'Religieux / Spirituel',
      key: 'R',
      fields: [
        { name: 'prayers', label: 'Prières obligatoires (0-5)', type: 'number', min: 0, max: 5 },
        { name: 'mosque', label: 'Prières en mosquée', type: 'number', min: 0 },
        { name: 'extra', label: 'Prières auxiliaires', type: 'number', min: 0 },
        { name: 'jeune', label: 'Jeûne aujourd\'hui', type: 'boolean' },
        { name: 'C1', label: 'Lecture Coran', type: 'boolean' },
        { name: 'C2', label: 'Étude Coran', type: 'boolean' },
        { name: 'R_m', label: 'Méditation / réflexion (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'R_e', label: 'Valeurs religieuses (0-10)', type: 'number', min: 0, max: 10, step: 0.5 },
        { name: 'R_r', label: 'Résilience / foi (0-10)', type: 'number', min: 0, max: 10, step: 0.5 }
      ]
    }
  ];

  const calculateScores = () => {
    const d = data;
    
    const P_s = Math.max(0, Math.min(10, 0.5 * (22 - (d.H_c || 0)) + 0.5 * ((d.N_h || 0) - 7)));
    const P_a = Math.min(10, ((d.E ? 1 : 0) + (d.N ? 1 : 0) + (d.J ? 1 : 0)) * 0.5 * 10);
    const P_n = 10 * (0.5 * (d.PD ? 1 : 0) + 1/3 * (d.Dj ? 1 : 0) + 1/6 * (d.Dn ? 1 : 0));
    const P = (8.5*P_s + 9*P_a + 9.5*P_n + 8*(d.P_h || 0)) / (8.5+9+9.5+8);

    const M_c1 = Math.min(10, (0.4*(d.Nl || 0) + 0.6*(d.Cp || 0)) * 0.1 * 10);
    const M_p = Math.min(10, 0.2*(d.Ps || 0)*0.07*10 + 0.5*(d.Pd || 0)*0.12*10 + 0.3*(d.Nt || 0)*0.1*10);
    const M_l = Math.min(10, (d.pages || 0) * 0.1);
    const M_c2 = 0.6 * (d.R_test || 0) + 0.4 * Math.min(10, d.ideas || 0);
    const M = (9.2*M_c1 + 9.9*M_p + 9*M_l + 10*M_c2) / (9.2+9.9+9+10);

    const E_a = 10 * (1 - 1/((d.nb_altruistes || 0)+1));
    const E_c = 10 * (1 - (d.nb_foolish || 0)/((d.nb_foolish || 0)+1));
    const Eth = (8.9*E_a + 9.3*(d.E_d || 0) + 9*(d.E_j || 0) + 9.7*E_c) / (8.9+9.3+9+9.7);

    const Em = 0.3*(d.Em_s || 0) + 0.2*(d.Em_g || 0) + 0.3*(d.Em_c || 0) + 0.2*(d.Em_e || 0);

    const S_e = Math.min(10, 0.5*(d.conv || 0) + 0.5*(d.qual_comm || 0));
    const S_i = Math.min(10, Math.max(0, 9 + 0.2*(d.good || 0) - 0.15*(d.bad || 0)));
    const S = ((d.S_r || 0) + S_e + S_i + (d.S_c || 0)) / 4;

    const C_i = Math.min(10, (d.ideas_n || 0) + (d.ideas_q || 0));
    const C_p = Math.min(10, (d.proj_n || 0) + (d.proj_q || 0));
    const C = (C_i + C_p + (d.C_r || 0)) / 3;

    const F_o = Math.min(10, (d.obj_q || 0) + (d.precision ? 1 : 0));
    const F_r = 10 * (d.done || 0) / Math.max(1, d.total || 1);
    const F = (F_o + F_r + (d.F_s || 0)) / 3;

    const P_r = (d.prayers || 0)*0.1 + (d.mosque || 0)*0.1 + (d.extra || 0)*0.2;
    const J = d.jeune ? 0.5 : 0;
    const R_p = Math.min(10, 5*(P_r + J + (d.C1 ? 1 : 0) + (d.C2 ? 1 : 0)));
    const R = (R_p + (d.R_m || 0) + (d.R_e || 0) + (d.R_r || 0)) / 4;

    const weights = { P: 0.121, M: 0.153, E: 0.144, Em: 0.096, S: 0.108, C: 0.131, F: 0.133, R: 0.153 };
    const total_w = Object.values(weights).reduce((a, b) => a + b, 0);
    Object.keys(weights).forEach(k => weights[k] /= total_w);

    const scores = { P, M, E: Eth, Em, S, C, F, R };
    const IFSJ = Object.keys(scores).reduce((sum, k) => sum + scores[k] * weights[k], 0);
    
    const min_axis = Math.min(...Object.values(scores));
    const max_axis = Math.max(...Object.values(scores));
    const coherence = max_axis > 0 ? min_axis / max_axis : 0;
    const IFSJ_star = IFSJ * (0.85 + 0.15*coherence);

    return { scores, IFSJ, IFSJ_star, coherence };
  };

  const handleSubmit = async () => {
    const results = calculateScores();
    const entry = {
      date: new Date().toISOString(),
      data,
      ...results
    };
    
    try {
      await window.storage.set(`ifsj:${Date.now()}`, JSON.stringify(entry));
      await loadHistory();
    } catch (error) {
      console.log('Sauvegarde locale seulement');
    }
    
    setShowResults(true);
  };

  const renderField = (field) => {
    const value = data[field.name];
    
    if (field.type === 'boolean') {
      return (
        <label className="flex items-center space-x-3 p-3 bg-gray-50 rounded-lg cursor-pointer hover:bg-gray-100">
          <input
            type="checkbox"
            checked={value || false}
            onChange={(e) => setData({...data, [field.name]: e.target.checked})}
            className="w-5 h-5 text-blue-600 rounded"
          />
          <span className="text-gray-700">{field.label}</span>
        </label>
      );
    }
    
    return (
      <div className="space-y-2">
        <label className="block text-gray-700 font-medium">{field.label}</label>
        <input
          type="number"
          value={value || ''}
          onChange={(e) => setData({...data, [field.name]: parseFloat(e.target.value) || 0})}
          min={field.min}
          max={field.max}
          step={field.step || 1}
          className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
        />
      </div>
    );
  };

  if (showResults) {
    const results = calculateScores();
    const radarData = Object.keys(results.scores).map(k => ({
      axis: k,
      value: results.scores[k]
    }));

    return (
      <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-6">
        <div className="max-w-6xl mx-auto">
          <div className="bg-white rounded-2xl shadow-xl p-8">
            <div className="text-center mb-8">
              <h1 className="text-4xl font-bold text-gray-800 mb-2">Résultats IFSJ</h1>
              <p className="text-gray-600">{new Date().toLocaleDateString('fr-FR')}</p>
            </div>

            <div className="grid md:grid-cols-2 gap-8 mb-8">
              <div className="bg-gradient-to-br from-blue-500 to-indigo-600 rounded-xl p-6 text-white">
                <Award className="w-12 h-12 mb-4" />
                <div className="text-5xl font-bold mb-2">{results.IFSJ.toFixed(2)}</div>
                <div className="text-xl">IFSJ</div>
              </div>
              
              <div className="bg-gradient-to-br from-purple-500 to-pink-600 rounded-xl p-6 text-white">
                <TrendingUp className="w-12 h-12 mb-4" />
                <div className="text-5xl font-bold mb-2">{results.IFSJ_star.toFixed(2)}</div>
                <div className="text-xl">IFSJ* (ajusté)</div>
              </div>
            </div>

            <div className="mb-8">
              <h3 className="text-2xl font-bold text-gray-800 mb-4">Vue d'ensemble</h3>
              <ResponsiveContainer width="100%" height={400}>
                <RadarChart data={radarData}>
                  <PolarGrid />
                  <PolarAngleAxis dataKey="axis" />
                  <PolarRadiusAxis domain={[0, 10]} />
                  <Radar name="Score" dataKey="value" stroke="#3b82f6" fill="#3b82f6" fillOpacity={0.6} />
                </RadarChart>
              </ResponsiveContainer>
            </div>

            <div className="grid md:grid-cols-4 gap-4 mb-8">
              {Object.entries(results.scores).map(([key, value]) => (
                <div key={key} className="bg-gray-50 rounded-lg p-4">
                  <div className="text-2xl font-bold text-gray-800">{value.toFixed(2)}</div>
                  <div className="text-sm text-gray-600">{sections.find(s => s.key === key)?.name}</div>
                </div>
              ))}
            </div>

            <div className="bg-blue-50 rounded-lg p-4 mb-6">
              <div className="text-lg font-semibold text-gray-800">Cohérence: {(results.coherence * 100).toFixed(1)}%</div>
              <div className="text-sm text-gray-600">Équilibre entre vos différents axes de vie</div>
            </div>

            <button
              onClick={() => { setShowResults(false); setCurrentSection(0); setData({}); }}
              className="w-full bg-blue-600 text-white py-3 rounded-lg font-semibold hover:bg-blue-700 transition"
            >
              Nouvelle Évaluation
            </button>
          </div>

          {history.length > 0 && (
            <div className="bg-white rounded-2xl shadow-xl p-8 mt-6">
              <h3 className="text-2xl font-bold text-gray-800 mb-4 flex items-center">
                <Calendar className="mr-2" /> Historique
              </h3>
              <div className="space-y-2">
                {history.slice(0, 10).map((entry, i) => (
                  <div key={i} className="flex justify-between items-center p-3 bg-gray-50 rounded-lg">
                    <span className="text-gray-600">{new Date(entry.date).toLocaleDateString('fr-FR')}</span>
                    <div className="flex gap-4">
                      <span className="font-semibold text-blue-600">IFSJ: {entry.IFSJ.toFixed(2)}</span>
                      <span className="font-semibold text-purple-600">IFSJ*: {entry.IFSJ_star.toFixed(2)}</span>
                    </div>
                  </div>
                ))}
              </div>
            </div>
          )}
        </div>
      </div>
    );
  }

  const section = sections[currentSection];
  const progress = ((currentSection + 1) / sections.length) * 100;

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-6">
      <div className="max-w-2xl mx-auto">
        <div className="bg-white rounded-2xl shadow-xl p-8">
          <div className="mb-6">
            <h1 className="text-3xl font-bold text-gray-800 mb-2">IFSJ - Questionnaire Journalier</h1>
            <div className="w-full bg-gray-200 rounded-full h-2">
              <div className="bg-blue-600 h-2 rounded-full transition-all" style={{width: `${progress}%`}}></div>
            </div>
            <p className="text-sm text-gray-600 mt-2">Section {currentSection + 1} sur {sections.length}</p>
          </div>

          <h2 className="text-2xl font-bold text-gray-800 mb-6">{section.name}</h2>
          
          <div className="space-y-4 mb-8">
            {section.fields.map(field => (
              <div key={field.name}>
                {renderField(field)}
              </div>
            ))}
          </div>

          <div className="flex gap-4">
            {currentSection > 0 && (
              <button
                onClick={() => setCurrentSection(currentSection - 1)}
                className="flex-1 bg-gray-200 text-gray-700 py-3 rounded-lg font-semibold hover:bg-gray-300 transition"
              >
                Précédent
              </button>
            )}
            
            {currentSection < sections.length - 1 ? (
              <button
                onClick={() => setCurrentSection(currentSection + 1)}
                className="flex-1 bg-blue-600 text-white py-3 rounded-lg font-semibold hover:bg-blue-700 transition"
              >
                Suivant
              </button>
            ) : (
              <button
                onClick={handleSubmit}
                className="flex-1 bg-green-600 text-white py-3 rounded-lg font-semibold hover:bg-green-700 transition flex items-center justify-center"
              >
                <Save className="mr-2" /> Calculer IFSJ
              </button>
            )}
          </div>
        </div>
      </div>
    </div>
  );
};

export default IFSJTracker;
